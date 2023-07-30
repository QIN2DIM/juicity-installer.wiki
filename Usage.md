## Get started

1. **One-Click deployment**

   在交互式引导下完成部署。脚本会在任务结束后打印代理客户端配置。

   ```shell
   python3 <(curl -fsSL https://ros.services/juicy.py) install
   ```

   也可以直接指定域名参数「一步到胃」：

   ```shell
   python3 <(curl -fsSL https://ros.services/juicy.py) install -d YOUR_DOMAIN
   ```

2. **Remove loads**

   这个指令会移除与 `juicity-server` 有关的一切依赖。需要注意的是，你必须指明与 `juicity-server` 绑定的域名才能安全卸载证书。

   ```shell
   python3 <(curl -fsSL https://ros.services/juicy.py) remove
   ```

## Advanced

初次部署成功后，你可以在下次会话中使用别名 `juicy` 唤起脚本，例如：

1. 移除负载：`juicy remove -d YOUR_DOMAIN`

2. 查看客户端配置：`juicy check`

   可以通过添加可选字段过滤输出，例如 `--nekoray`, `--clash`。CLI可以识别任意长度的命名空间（与 docker CLI 操作镜像 ID 类似）
    - `juicy check --neko` 等价于 `juicy check --nekoray`
    - `juicy check --clash`
  


3. 刷新服务配置：`juicy install -d YOUR_DOMAIN`

   初次部署成功再次执行 `install` 命令时会跳过证书安装步骤，相当于仅重置了 `uuid`, `password`, `server` 等必选字段。

## Client

### NekoRay

使用 [NekoRay](https://github.com/MatsuriDayo/nekoray)，[下载](https://github.com/MatsuriDayo/nekoray/releases) 适用于你操作系统的最新版的客户端软件，添加自定义代理核心 `juicity`。
