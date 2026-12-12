[English](#english) | [中文](#中文)

## English

### Connect to MongoDB with a private CA (self-signed certificate)

When the MongoDB server certificate is signed by a private CA (for example a self-hosted replica set),
pass that CA to AgileConfig. Otherwise the driver fails with
`The remote certificate is invalid because of errors in the certificate chain: UntrustedRoot`.

Two equivalent ways:

```shell
# 1) connection string option, the same form mongosh and the other official drivers accept
-e db__conn="mongodb://user:pwd@mdb1.example.com:27017/db?replicaSet=rs0&authSource=admin&tls=true&tlsCAFile=/certs/ca.crt" \
-v /host/path/ca.crt:/certs/ca.crt:ro \

# 2) dedicated setting, keeps the connection string portable across environments
-e db__tls__caFile=/certs/ca.crt \
-v /host/path/ca.crt:/certs/ca.crt:ro \
```

Complete example:

```shell
sudo docker run \
  --restart=always \
  --name agile_config \
  -e TZ=Asia/Shanghai \
  -e db__provider=mongodb \
  -e db__conn="mongodb://root:password@mdb1.example.com:27017,mdb2.example.com:27017,mdb3.example.com:27017/AgileConfig?replicaSet=rs0&authSource=admin&tls=true" \
  -e db__tls__caFile=/certs/ca.crt \
  -v /host/path/ca.crt:/certs/ca.crt:ro \
  -p 2371:5000 \
  -d kklldog/agile_config:latest
```

| Setting | Environment variable | Description |
|---|---|---|
| `db:tls:caFile` | `db__tls__caFile` | Path of the CA file (PEM or DER). A relative path resolves against the application directory. Mount the file into the container first. |
| `db:tls:ca` | `db__tls__ca` | Inline CA content: PEM (write line breaks as `\n`) or Base64 encoded DER. Useful when the certificate is injected as a secret instead of a file. |
| `db:tls:allowInvalidHostnames` | `db__tls__allowInvalidHostnames` | Skip the host name check only; chain validation still applies. |
| `db:tls:allowInvalidCertificates` | `db__tls__allowInvalidCertificates` | Skip certificate validation completely. Debug only. |
| `db:tls:checkCertificateRevocation` | `db__tls__checkCertificateRevocation` | Check CRL / OCSP while building the chain from `caFile` / `ca`. |

> - When none of them is set, the behavior is identical to previous versions (the OS trust store is used).
> - The boolean options default to `false` and never enable TLS on their own. When custom TLS settings are effective (for example a CA is configured), TLS is enabled automatically unless the connection string explicitly says `tls=false` (or `ssl=false`), which always wins.
> - Rebuilt certificate chains keep the serverAuth (`1.3.6.1.5.5.7.3.1`) usage constraint, so a certificate that only allows clientAuth is still rejected.
> - Per environment override: `db:env:{TEST|STAGING|PROD}:tls:*`; a missing key falls back to `db:tls:*`.
> - `tlsCAFile`, `tlsAllowInvalidCertificates` and `tlsAllowInvalidHostnames` (including the legacy `ssl` prefix) are recognized by AgileConfig and stripped from the connection string before it reaches the .NET driver, which does not support them natively. All other options are passed through.
> - Client certificates (mTLS, `tlsCertificateKeyFile`) are not supported yet; a clear error is returned.
> - `ca.crt` only contains the public key and is safe to distribute. Mount **only `ca.crt`** into the container, never the CA or server private key.
> - The private CA is additional trust: certificates already trusted by the OS still work.

## 中文

### 连接启用 TLS 的 MongoDB（私有 CA / 自签证书）

MongoDB 使用私有 CA 签发服务端证书时（例如自建的三节点副本集），必须把这份 CA 交给 AgileConfig，否则会报
`The remote certificate is invalid because of errors in the certificate chain: UntrustedRoot`。

支持两种写法，任选其一。

**方式一：连接串参数**（与 `mongosh` 等官方客户端写法一致）

```shell
-e db__conn="mongodb://user:pwd@mdb1.example.com:27017/db?replicaSet=rs0&authSource=admin&tls=true&tlsCAFile=/certs/ca.crt" \
-v /host/path/ca.crt:/certs/ca.crt:ro \
```

**方式二：独立配置项**（推荐，连接串可以在不同环境间复用）

```shell
-e db__tls__caFile=/certs/ca.crt \
-v /host/path/ca.crt:/certs/ca.crt:ro \
```

完整示例：

```shell
sudo docker run \
  --restart=always \
  --name agile_config \
  -e TZ=Asia/Shanghai \
  -e db__provider=mongodb \
  -e db__conn="mongodb://root:password@mdb1.example.com:27017,mdb2.example.com:27017,mdb3.example.com:27017/AgileConfig?replicaSet=rs0&authSource=admin&tls=true" \
  -e db__tls__caFile=/certs/ca.crt \
  -v /host/path/ca.crt:/certs/ca.crt:ro \
  -p 2371:5000 \
  -d kklldog/agile_config:latest
```

配置项说明：

| 配置项 | 环境变量 | 说明 |
|---|---|---|
| `db:tls:caFile` | `db__tls__caFile` | CA 证书文件路径，支持 PEM / DER。相对路径基于程序目录解析。容器内必须先挂载该文件 |
| `db:tls:ca` | `db__tls__ca` | 直接内联 CA 内容。可为 PEM（换行写成 `\n`），也可为 Base64 编码的 DER，适合证书以 Secret 注入、无法挂载文件的场景 |
| `db:tls:allowInvalidHostnames` | `db__tls__allowInvalidHostnames` | 只跳过主机名校验，证书链校验仍然生效 |
| `db:tls:allowInvalidCertificates` | `db__tls__allowInvalidCertificates` | 完全跳过证书校验，仅用于排查问题，生产环境不要开启 |
| `db:tls:checkCertificateRevocation` | `db__tls__checkCertificateRevocation` | 使用 `caFile` / `ca` 建立证书链时是否检查 CRL / OCSP |

> 💥注意：
> - 未配置以上任何一项时，程序行为与旧版本完全一致（使用操作系统的默认信任库），不需要修改已有部署。
> - 三个布尔项默认就是 `false`，不会单独触发 TLS；只有自定义 TLS 配置真正生效时（例如配置了 CA），才会在连接串未显式写 `tls=false` 的情况下自动启用 TLS。连接串里显式的 `tls=false`（或 `ssl=false`）始终优先。
> - 重建证书链时会保留服务端用途约束（serverAuth `1.3.6.1.5.5.7.3.1`），仅包含 clientAuth 用途的证书仍会被拒绝。
> - 每个环境可以单独覆盖：`db:env:{TEST|STAGING|PROD}:tls:*`，未配置的项自动回退到全局 `db:tls:*`。
> - 连接串里的 `tlsCAFile`、`tlsAllowInvalidCertificates`、`tlsAllowInvalidHostnames`（含 `ssl` 前缀的旧写法）会被 AgileConfig 识别并从连接串中剥离后再交给 .NET 驱动——.NET 驱动本身不支持这些参数，其余参数原样透传。
> - 客户端证书（mTLS，`tlsCertificateKeyFile`）暂不支持，配置该参数会得到明确的错误提示。
> - `ca.crt` 只包含公钥，可以安全分发。容器内**只挂载 `ca.crt`**，不要挂载 CA 私钥或服务端私钥。
> - 私有 CA 是**追加信任**：操作系统已信任的公共证书依然可以连接，同一份配置可以在公网托管 MongoDB 与自建集群之间切换。
