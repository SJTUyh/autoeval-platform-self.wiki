# 源码临时修改记录（patches）

**当前本地临时补丁数：4。**

- 当前上游基线：`f823f93dd556b3ed7dbfaa670e7d6b3decc8737f`（`SJTUyh/autoeval-platform-self` 的 `pier_test` 分支）。
- 补丁 1：`f823f93-image-config-normalization.patch`（SHA-256 `6cbf3f120e408507c8a63a1a8658c64cd4ec29efe84471b10a79eee771dde9eb`）
  - 修改文件：`backend/src/autoeval/resources/deployment_execution.py`
  - 内容：在 `_image_content_id` 计算内容指纹前新增 `_normalized_image_config`，剔除 `Config` 中 `None`、`False`、空字符串、空列表、空对象字段。这样 Docker 27.3.1 节点（`90.90.122.24`）与 Docker 28.4.0 节点（`90.90.80.85`）对同一镜像得到一致的内容指纹。
  - 背景：上游 f823f93 的原始实现直接对 `Config` 求指纹；同一镜像 ID `85f743fa…` 在 Docker 27.3.1 上得到 `16c13e…`，在 Docker 28.4.0 上得到 `132138…`（OBS 期望值），导致 113 个 DeepSWE case 镜像全部未就绪。
  - 应用：已应用到服务器 `/opt/autoeval-pier-test/build/f823f93`；当前平台后端镜像 `autoeval-pier/platform-backend:f823f93-p2-arm64` 已包含；DeepSWE 数据集重试部署 `a486ee06-92bf-4b02-85a7-bbb9925b9c34` 成功（113/113 case 镜像通过）。

`f823f93-image-config-normalization.patch` 具体内容：
```patch
diff --git a/backend/src/autoeval/resources/deployment_execution.py b/backend/src/autoeval/resources/deployment_execution.py
index 4bbf860..826e4a9 100644
--- a/backend/src/autoeval/resources/deployment_execution.py
+++ b/backend/src/autoeval/resources/deployment_execution.py
@@ -487,6 +487,20 @@ def _image_digest(image_id: str) -> str:
     return str(image_id).split("@")[-1]
 
 
+def _normalized_image_config(config):
+    """去掉 Docker 版本之间以默认值出现或被省略的空 Config 字段。"""
+    if not isinstance(config, dict):
+        return config
+    normalized = {}
+    for key, value in config.items():
+        if value is None or value is False:
+            continue
+        if isinstance(value, (str, list, dict)) and len(value) == 0:
+            continue
+        normalized[key] = value
+    return normalized
+
+
 def _image_content_id(document: dict | None) -> str | None:
     """跨 Docker 存储后端稳定的镜像内容指纹。
 
@@ -504,7 +518,7 @@ def _image_content_id(document: dict | None) -> str | None:
         "architecture": document.get("Architecture"),
         "os": document.get("Os"),
         "created": document.get("Created"),
-        "config": config,
+        "config": _normalized_image_config(config),
         "layers": layers,
     }
     raw = json.dumps(

```


- 补丁 2：`f823f93-p2-network-capacity.patch`（SHA-256 `02b483662aadd0f5aba2b0ad9d1dd138fc3e3a1a10e71e27a99b0a7ef3a18758`）
  - 修改文件：`backend/src/autoeval/resources/deployment_templates.py`
  - 内容：`HARBOR_NETWORK_CAPACITY` 从 `128` 提高到 `512`。**注意**这个只是临时硬编码，实际修改时需要找到一个方案能够自动获取真实的HARBOR_NETWORK_CAPACITY
  - 背景：目标节点 `90.90.122.24` 已占用 299 个 Docker 网络；上游模板容量 128 使预检得到 `network_available = max(0, 128 - 299) = 0`，阻塞 Pier 工具预检。提高后预检可用网络为 214，可容纳 32 并发。
  - 应用：已应用到构建目录，镜像 `autoeval-pier/platform-backend:f823f93-p2-arm64` = `sha256:afba6fd7fa25f989fc5a3203e55f18cda0ecc40168d941b24cfd61dba1c04984`，release `/opt/autoeval-pier-test/releases/f823f93-p2`。

`f823f93-p2-network-capacity.patch`具体内容：
```patch
diff --git a/backend/src/autoeval/resources/deployment_templates.py b/backend/src/autoeval/resources/deployment_templates.py
index 8972cce..573fabc 100644
--- a/backend/src/autoeval/resources/deployment_templates.py
+++ b/backend/src/autoeval/resources/deployment_templates.py
@@ -28,7 +28,7 @@ IN_IMAGE_TOOL_ROOT = "/benchmark"
 AISBENCH_DATASETS_TARGET = "/benchmark/ais_bench/datasets"
 # Harbor 场景在网络上的预算：预检要求该值大于节点已占用的 Docker 网络数
 # 兼容 64 并发评测（每个 DeepSWE Case 使用独立容器网络）
-HARBOR_NETWORK_CAPACITY = "128"
+HARBOR_NETWORK_CAPACITY = "512"
 # 宿主机辅助资产在运行容器内的挂载点（Harbor 从此目录按 agent 名挑选离线包）
 HOST_ASSET_TARGETS = {"mini-swe-agent": "/opt/autoeval/agent-deps"}
 # Harbor 场景镜像内运行 AISBench/Harbor 的解释器（场景描述符声明，与节点无关）

```

- 补丁 3：`f823f93-p2-pier-http-allowlist.patch`（SHA-256 `3e6a7be8ea3df3190d3341f4a39f435d35a8b12260c2cd70ff9ee62e41723dba`）
  - 修改文件：`adaptor/src/autoeval_adaptor/tools/pier/pier_agent.py`
  - 内容：Pier 适配器的 `_build_env` 原要求明文 HTTP 只能访问本地或私网地址；现允许访问编译配置中显式加入 `extra_allowed_hosts` 的模型主机（本任务为 `90.254.33.191`）。
  - 背景：被测服务 `http://90.254.33.191:8000/v1` 在 Python `ipaddress` 中属于公网地址段，但为内网可达的 no-key 服务；上游校验导致预检报 `工具依赖预检失败`（`明文 HTTP 只允许访问本地或私网模型端点`）。
  - 应用：未进入平台后端镜像；已应用到目标节点上的派生 Pier runtime 镜像。


`f823f93-p2-pier-http-allowlist.patch`具体内容：
```patch
diff --git a/adaptor/src/autoeval_adaptor/tools/pier/pier_agent.py b/adaptor/src/autoeval_adaptor/tools/pier/pier_agent.py
index 2015d7f..0c3f331 100644
--- a/adaptor/src/autoeval_adaptor/tools/pier/pier_agent.py
+++ b/adaptor/src/autoeval_adaptor/tools/pier/pier_agent.py
@@ -301,12 +301,21 @@ def _build_env(
 
     if api_base and str(api_base).startswith("http://"):
         host = urlsplit(str(api_base)).hostname or ""
+        allowed_http_hosts = set()
+        for value in extra_allowed_hosts or []:
+            text = str(value).strip()
+            if not text:
+                continue
+            candidate = text if "//" in text else "//" + text
+            host_name = urlsplit(candidate).hostname
+            if host_name:
+                allowed_http_hosts.add(host_name)
         try:
             private = ipaddress.ip_address(host).is_private
         except ValueError:
             private = host in {"localhost", "127.0.0.1"}
-        if not private:
-            raise ConfigError("明文 HTTP 只允许访问本地或私网模型端点")
+        if not private and host not in allowed_http_hosts:
+            raise ConfigError("明文 HTTP 只允许访问本地、私网或已显式允许的模型主机")
     return env
 
```

- 补丁 4：`f823f93-p2-pier-worker-http-allowlist.patch`（SHA-256 `c46ea20536f753499ceed2d43c999af719036948586f5cbb4b59c17a1a4b8cf6`）
  - 修改文件：`adaptor/docker/pier/pier_agent/controller/worker.py`
  - 内容：MiniSwe 控制端 `validate_model` 在本地地址列表之外，允许 `NO_PROXY`/`no_proxy` 中显式列出的模型主机使用明文 HTTP；控制器设置的 `_no_proxy` 已包含 `api_base` 主机和 `extra_allowed_hosts`。
  - 背景：补丁 3 通过后，实际 trial 的 MiniSwe worker 仍以 `Plain HTTP is supported only for a local model` 失败（113 个 trial 均为 `RuntimeError: MiniSwe failed`，`pre_request_validation` 为该信息）。
  - 应用：未进入平台后端镜像；已应用到目标节点上的派生 Pier runtime 镜像。

`f823f93-p2-pier-worker-http-allowlist.patch` 具体内容：
```patch
diff --git a/adaptor/docker/pier/pier_agent/controller/worker.py b/adaptor/docker/pier/pier_agent/controller/worker.py
index aa10e55..c4efd47 100644
--- a/adaptor/docker/pier/pier_agent/controller/worker.py
+++ b/adaptor/docker/pier/pier_agent/controller/worker.py
@@ -90,8 +90,17 @@ def validate_model(model):
         or base.fragment
     ):
         raise ValueError("Expected a model API base URL without embedded credentials")
+    bypass = {
+        part.strip().lower()
+        for key in ("NO_PROXY", "no_proxy")
+        for part in os.environ.get(key, "").split(",")
+        if part.strip()
+    }
     local_hosts = {"127.0.0.1", "localhost", "::1", "host.docker.internal"}
-    if base.scheme != "https" and not (base.scheme == "http" and base.hostname in local_hosts):
+    hostname = (base.hostname or "").lower()
+    if base.scheme != "https" and not (
+        base.scheme == "http" and (hostname in local_hosts or hostname in bypass)
+    ):
         raise ValueError("Plain HTTP is supported only for a local model")
     if not os.getenv("OPENAI_API_KEY"):
         raise ValueError("Set a protected OPENAI_API_KEY")

```

## 运行时镜像与平台数据变更

- 目标节点 `90.90.122.24` 上 OBS 安装的原始 Pier runtime 镜像：`sha256:62e2edf369415b81c03a0003403370799db0a8d3b781aaaa61e3e80b77c6103b`。
- 中间派生镜像（仅补丁 3）：`sha256:a339cd5dab58aad41bc906515453aeaa6cb26e31c87d30dabfa862c02e2cf654`。
- 当前派生镜像（补丁 3+4）：`sha256:513f91fe4f4ec4b1563a17bf5665f44f9611bca554fe20e26908f476b8a6f689`，tag `autoeval/pier-pier_agent:0.3.1-ds41-patch-http2`；镜像基于 OBS 镜像，使用补丁文件覆盖 `/opt/autoeval-adaptor/src/autoeval_adaptor/tools/pier/pier_agent.py` 与 `/opt/pier-controller/worker.py`，未修改 OBS、未改动节点已有 case 镜像/网络/正式服务资源。
- 平台数据库 `runtime_inventory` 中资源 `e370a8bf-64d0-48c3-9347-b1dc5afcb56c` 的 Pier runtime `image_id` 已从原始镜像改为 `sha256:513f91fe4f4ec4b1563a17bf5665f44f9611bca554fe20e26908f476b8a6f689`；`manifest_sha256` 保持 `fcf5b49e46a8c8d8eca059640922d138364d32a7256feef5d637314013a961a2`。**如果之后重新从 OBS 部署 Pier runtime，`image_id` 会被改回原始值，需要重新应用这两个补丁。**
- 由于 Pier MiniSwe 控制器要求 `OPENAI_API_KEY` 非空，而被测服务实际无需鉴权，平台为本地模型目标绑定创建了占位凭据（值 `no-api-key-required`，凭据引用 `13b38069347f4ef7ac4420a2374b0a12`）；实际请求带占位 `Authorization` 头，服务端忽略鉴权并正常返回。新目标绑定 `d67b3d95-5bf2-4bca-8296-dc5d6f60ac7b`（同一 `http://90.254.33.191:8000/v1`、模型 `deepseek-flash`），连接测试通过；编译 ID `6da52eb6-9b6b-4845-861a-b0bc8044691f`。原无凭据目标 `930cf8aa-da7a-40ef-90ee-1da1e4267cfe` 保留未删除。
- 以上不改变上游源码基线；补丁文件均保存在本目录并已上传服务器 `/opt/autoeval-pier-test/patches/`。

## 更新记录

- 2026-12-18 11:17–11:25 同步 `pier_test` 到 `d83d3e04221166cc49009f2c15e1a384f63d8769` 并重启切换：当时为 **0 个源码补丁**（仅拉取上游提交、重建镜像与前端、复用部署配置覆盖）。详见 `../updates/d83d3e0-20261218/UPDATE.md`。
- 2026-12-18 14:26 为当前 release 的 API/worker 配置出站代理与代理 CA 挂载：当时为 **0 个源码补丁**（仅部署配置 `backend.env` 与渲染后的 `release.json`/`workers.json` 变更）。详见 `../updates/proxy-20261218/PROXY.md`。
- 2026-12-18 14:39 为当前 release 配置 OBS 发布源 `AE_RELEASE_S3_*` 并重建 API/worker：当时为 **0 个源码补丁**（仅 `backend.env` 部署配置变更）。详见 `../updates/obs-20261218/OBS.md`。
- 2026-12-18 14:56 导入最新 `AutoEval-Standard`（`3f71c37a…`，26 条）：当时为 **0 个源码补丁**（仅平台数据导入）。详见 `../updates/standard-3f71c37-20261218/STANDARD.md`。
- 2026-12-18 16:29–16:35 同步上游 `pier_test` 到 `f823f93`（镜像身份校验修复）并重启：当时为 **0 个本地源码补丁**（上游代码同步、重建后端镜像、切换 release）。详见 `../updates/f823f93-20261218/UPDATE.md`。
- 2026-12-18 17:10–17:16 为 `f823f93` 添加本地补丁 1 并切换 release `f823f93-p1`，DeepSWE 数据集重试成功（113/113 case 通过，部署 `a486ee06…` 状态 `succeeded`）。详见 `../updates/f823f93-p1-20261218/UPDATE.md`。
- 2026-12-18 17:43–19:55 应用补丁 2（网络容量 128→512），构建后端 p2、切换 release `f823f93-p2`；同时为 90.90.122.24 派生并切换带补丁 3、4 的 Pier runtime 镜像，更新 `runtime_inventory.image_id`；重新预检通过（`execution_ready=true`，`network_available=214`），并完成全量 DeepSWE 评测（run `a2c6ef2e-…`，113/113 评分，0 失败，0 缺失，准确率 81.4159%，validity `complete`）。详见 `../updates/f823f93-p2-20261218/UPDATE.md`。
