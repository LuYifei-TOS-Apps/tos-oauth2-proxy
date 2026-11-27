# OAuth2 Proxy for TOS

OAuth2 Proxy sits in front of web applications and authorizes access through a configured identity provider.

1. Install the package for your NAS architecture on TOS 7 with Docker Engine. In Docker Manager, read `/config/.initial-password` in the `oauth2-proxy` container. The bootstrap username is `admin`.
2. From the NAS, verify the local sample at `http://127.0.0.1:19183/` with the generated credentials using an HTTP Basic Auth client. The placeholder provider entries use a reserved hostname and are for this offline test.
3. Update `/config/oauth2-proxy.cfg` with your provider, permitted users and an upstream. Register your HTTPS callback URL ending in `/oauth2/callback` with the provider. Enable secure cookies and set the reverse proxy settings for your deployment. Remove the sample `htpasswd_file` setting before exposing an OAuth-only service. Restart the service after updating its configuration.
4. Back up the application data directory mounted at `/config`, including the cookie secret and provider settings. Limit access to the backup and to the upstream service's direct ports.

## TOS 使用说明

在装有 Docker Engine 的 TOS 7 上安装对应架构的包。初始用户名为 `admin`，可通过 Docker 管理器在 `oauth2-proxy` 容器内读取 `/config/.initial-password`。从 NAS 本机使用 HTTP Basic Auth 访问 `http://127.0.0.1:19183/` 验证示例。

使用前请在 `/config/oauth2-proxy.cfg` 配置身份提供商、允许访问的用户和上游应用。为 HTTPS 地址注册 `/oauth2/callback` 回调，开启安全 Cookie，根据部署设置反向代理。仅使用 OAuth 时，请移除示例的 `htpasswd_file` 配置。更新后重启容器，并妥善保护 `/config` 对应的应用数据目录备份。

[Upstream / 上游项目](https://github.com/oauth2-proxy/oauth2-proxy) · [Configuration / 配置](https://oauth2-proxy.github.io/oauth2-proxy/configuration/overview/) · [License / 许可证](https://github.com/oauth2-proxy/oauth2-proxy/blob/v7.15.6/LICENSE)

[Privacy policy / 隐私政策](PRIVACY.md)
