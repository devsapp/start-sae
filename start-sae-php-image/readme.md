<h1 align="center">SAE 组件快速应用</h1>
<p align="center" class="flex justify-center">
  <a href="https://nodejs.org/en/" class="ml-1">
    <img src="https://img.shields.io/badge/node-%3E%3D%2010.8.0-brightgreen" alt="node.js version">
  </a>
  <a href="https://github.com/devsapp/start-sae/blob/master/LICENSE" class="ml-1">
    <img src="https://img.shields.io/badge/License-MIT-green" alt="license">
  </a>
  <a href="https://github.com/devsapp/start-sae/issues" class="ml-1">
    <img src="https://img.shields.io/github/issues/devsapp/start-sae" alt="issues">
  </a>
</p>

# 使用 SAE 组件部署 PHP 镜像

此模板使用 Nginx 和 PHP-FPM 在容器的 80 端口提供示例页面。构建文件位于模板的 `src/code` 目录，初始化后对应项目中的 `code` 目录。

## 升级说明

- 初始化时必须填写 `imageUrl`。请准备一个目标 SAE 应用可拉取的镜像地址，并为每次构建使用新的版本标签。模板不再指定公共演示镜像。
- 示例改用 Alpine 3.24 中的 PHP 8.4 软件包，要求 CLI 和 FPM 至少为 8.4.29。Redis、Swoole、GD 和 Zip 等扩展使用同一 Alpine 分支的软件包。自定义扩展请检查 PHP 8.4 兼容性和配置路径 `/etc/php84`。
- 已部署的应用不会随模板升级。请重建镜像，并在现有项目的 `s.yaml` 中更新 `services.function-test.props.application.code.imageUrl` 后重新部署。已有项目也可以使用其他经过验证的镜像，前提是它监听 80 端口。
- PHP 已发布[安全更新](https://www.php.net/news/2026-10-21-3/php-8-4-27-released)。请定期重建镜像，更新运行时和依赖。

## 初始化项目

1. 在容器镜像服务中准备仓库，确认 SAE 具有拉取权限。
2. 执行 `s init start-sae-php-image`，按提示输入地域、应用名称和完整镜像地址。可先填写计划推送的镜像标签，再按下一节构建该镜像。
3. 进入生成的项目目录，核对 `s.yaml` 中的 `imageUrl`。若已提供经过验证的镜像，可以直接进入部署步骤。

## 构建和验证

将下面的示例地址替换为初始化时填写的地址。请在已安装 Docker 和 Make 的环境中执行。

```sh
export IMAGE=registry.example.com/team/php-demo:20261221-1
make -C code build
docker run --rm "$IMAGE" php -v
docker run --rm "$IMAGE" php -m
docker run --rm -p 127.0.0.1:8080:80 "$IMAGE"
```

在另一个终端执行 `curl -fsS http://127.0.0.1:8080/`，确认页面包含 `Hello SAE`。测试完成后，在原终端按 Ctrl+C 停止容器。

登录自己的镜像仓库，确认 `IMAGE` 与 `s.yaml` 配置一致，再执行 `make -C code push`。构建和推送均需要显式设置 `IMAGE`。

## 部署

`s deploy` 使用配置中的远端镜像。运行前请确认镜像已经推送，并检查地域、镜像拉取权限和网络配置。默认的 `slb: auto` 会创建公网访问入口，使用云资源可能产生费用。

确认配置后，在项目目录执行 `s deploy`，再通过返回的访问地址验证页面。
