[![Lin contributors sharing a package at a lakeside workbench](https://raw.githubusercontent.com/lin-community/.github/main/profile/workbench.webp)](https://github.com/lin-community/awesome-lin)

<div align="center">

# Lin Community

**[Packages](https://linlang-dev.github.io/packages/)** · **[Awesome Lin](https://github.com/lin-community/awesome-lin)** · [Ideas](https://github.com/lin-community/awesome-lin#are-we-ready-yet)

We maintain libraries, bindings and tools beyond the [Lin](https://github.com/linlang-dev) standard library.<br>我们一起维护 Lin 标准库之外的包、原生绑定和开发工具。

</div>

## Try it · 快速上手

In your project root, add [uuid](https://linlang-dev.github.io/packages/#lin-community/uuid) and generate a UUIDv7.<br>在项目根目录添加 `uuid` 包，试着生成一个 UUIDv7。

```sh
lin search uuid
lin add lin-community/uuid
```

```lin
import uuid

pub fun Main() -> I64 {
    let id = uuid.NewV7()
    Println(id.ToString())
    0
}
```

Use this `Main` as your entry point, then run `lin run .` in the directory containing `lin.toml`.<br>用上面的 `Main` 作为程序入口，在 `lin.toml` 所在目录执行 `lin run .`。

## By topic · 项目源码

- **Web · 网络**　[router](https://github.com/lin-community/router) · [url](https://github.com/lin-community/url)
- **CLI · 终端**　[ansi](https://github.com/lin-community/ansi) · [progress](https://github.com/lin-community/progress)
- **Data · 数据**　[csv](https://github.com/lin-community/csv) · [toml](https://github.com/lin-community/toml)
- **Tools · 工具**　[dotenv](https://github.com/lin-community/dotenv) · [semver](https://github.com/lin-community/semver)
- **2D · 图形**　[draw2d](https://github.com/lin-community/draw2d) · [vecmath](https://github.com/lin-community/vecmath)

[All repositories](https://github.com/orgs/lin-community/repositories) · [Showcase](https://github.com/lin-community/awesome-lin#showcase-projects)

## Join in · 参与社区

Missing a library? [Request a package](https://github.com/lin-community/awesome-lin/issues/new?template=wanted_package.yml). Already building one? [List your project](https://github.com/lin-community/awesome-lin/blob/main/CONTRIBUTING.md) or [find co-maintainers](https://github.com/lin-community/awesome-lin/issues).<br>还缺什么库？欢迎[提出需求](https://github.com/lin-community/awesome-lin/issues/new?template=wanted_package.yml)。已有项目也可以[申请收录](https://github.com/lin-community/awesome-lin/blob/main/CONTRIBUTING.md)或[寻找共同维护者](https://github.com/lin-community/awesome-lin/issues)。

[Publish](https://github.com/linlang-dev/packages#publish-a-library) · [Lin CLI](https://github.com/linlang-dev/lin) · [Code of conduct](https://github.com/lin-community/.github/blob/main/CODE_OF_CONDUCT.md)

Projects use Apache 2.0 unless their repositories specify another license.<br>除各仓库另有说明外，社区项目采用 Apache 2.0 许可。
