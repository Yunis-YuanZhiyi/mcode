# MCode 发布仓库

本仓库同时推送到 Gitee（`yzydeer/mcode`）和 GitHub（`Yunis-YuanZhiyi/mcode`）。
MCode 联网时会自动读取这里的 `release/` 目录来判断有没有新版本，**不需要上传安装包或 version.json 也能提示用户**。

## 发一个新版本要做的事

**通常不用手写**：在主仓库运行 `scripts\006-package-mcode.bat` 打包，结束时会自动把主仓库的
`release/<版本号>.md` 复制到本仓库 `release/<版本号>.md`，并在末尾附上「GitHub 发行版下载」链接
（打包时加 `--download-link "SharePoint 下载=https://…"` 可再附 SharePoint 链接）。然后：

1. 在 GitHub 建发行版 `v<版本号>`，上传安装包和 `version.json`。
2. 打开本仓库生成的 md 核对一遍（需要时手工补链接，重复打包不会丢）。
3. **最后**提交并推送到 Gitee 和 GitHub——推上去用户就会收到提示。

手写时：在 `release/` 下新建 `<版本号>.md`（复制 `release/_模板.md` 改），末尾 `## 下载地址` 小节一行写一个链接。

用户下次打开 MCode（或在「帮助 → 检查更新」手动检查）就会弹出「发现新版本」，
弹框里列出你写的每个下载链接（可直接打开或复制），下面是发布说明正文。

## 软件怎么识别

- 只看 `release/` 目录下文件名形如 `1.16.md`、`2.0.md`、`1.16.1.md` 的文件；
  按**数字**比大小（`1.16` 比 `1.9` 新），取最大的一份。
- 文件名里的版本号比用户本机版本高，就提示新版。正文里写的版本号不作数，以文件名为准。
- 其它文件（`README.md`、`_模板.md`、图片等）会被忽略。

## md 写法

```markdown
# MCode V1.16

发布时间：2026-11-20

## 本版亮点

1. ……

## 功能新增

1. ……

## BUG 修复

1. ……

## 下载地址

- [Gitee 下载](https://gitee.com/yzydeer/mcode/releases/tag/v1.16)
- [SharePoint 下载（公司内网）](https://xxx.sharepoint.com/:f:/s/...)
```

| 部分 | 作用 | 必填 |
|---|---|---|
| `# 标题` | 一级标题，弹框里不重复显示 | 否 |
| `发布时间：YYYY-MM-DD` | 显示在弹框顶部；写成 `2026-11-xx` 这类占位时不显示 | 否 |
| 其它 `##` 小节 | 原样作为发布说明正文显示 | 否 |
| `## 下载地址` | 小节标题也可以写「下载链接」「更新链接」「下载」。小节内每行一个链接：`[名称](网址)`，或 `名称：网址`，或直接贴网址（按域名自动命名为 Gitee / GitHub / SharePoint） | 建议 |

注意：

- 只认 `http://` / `https://` 链接，其它写法会被忽略。
- 没写下载地址时，弹框只给出这份 md 在 Gitee / GitHub 上的网页地址。
- 用户可以在弹框里勾「不再自动提醒此版本」，之后启动不再弹这个版本；发更高版本号的 md 会重新提醒。
- 如果同时上传了安装包和 `version.json`（旧的在线更新清单），两者版本一致时弹框会把清单里的发布页也加进链接列表。

## 用自动 Agent 提交 Issue 并附上图片

这段只针对 GitHub 上的 `Yunis-YuanZhiyi/mcode`。Gitee 的权限和附件不是这一套。

文字 Issue 和文字评论，用已经登录的 GitHub 账号就能提交，不必先成为本仓库协作者。图片要另算。`gh issue create --attach` 和 `gh issue comment --attach` 会把文件传到 GitHub 的附件接口。这个接口只接受本仓库的**写入（Write）**、维护或管理权限。只读或分拣权限会被拒绝，命令行提示：

```text
attaching files requires write access to the repository
```

没有写入权限时，Agent 只能把图片贴进已经登录的浏览器。粘贴必须让浏览器处在前台，会抢走使用者的鼠标和键盘。macOS 也不允许程序读取浏览器的 Cookie，所以不能在后台借用网页登录来上传。

因此：要用自动 Agent 提交带图片的 Issue，向本仓库作者申请成为协作者，角色选**写入（Write）**。只给只读或分拣不够。邀请接受之后，Agent 用下面的命令附图片，不再打开浏览器，也不动鼠标和键盘。`--attach` 失败就停下来说明原因，不要改去控制浏览器。

### 操作

1. 安装 [GitHub CLI](https://cli.github.com/)，执行 `gh auth login`。经典个人访问令牌需要 `repo` 范围。令牌范围代替不了仓库角色：有 `repo` 范围、但在本仓库仍是只读时，附件一样传不上去。
2. 把 GitHub 用户名发给仓库作者。请对方在本仓库 **Settings → Collaborators** 里邀请，角色选 **Write**。
3. 接受邀请。可以在 GitHub 的通知或仓库邀请页接受，也可以用命令行。先列出还没接受的邀请，再按里面的 id 接受：

   ```bash
   gh api user/repository_invitations
   gh api -X PATCH user/repository_invitations/<邀请 id>
   ```

4. 确认权限已经生效：

   ```bash
   gh api repos/Yunis-YuanZhiyi/mcode --jq .permissions
   ```

   `push` 为 `true` 才算可以附图片。`pull` 为 `true` 且 `push` 为 `false`，表示邀请还没接受，或者角色仍是只读。

5. 提交 Issue 并附上图片：

   ```bash
   gh issue create --repo Yunis-YuanZhiyi/mcode \
     --title "标题" --body-file 正文.md --attach ./截图.png

   gh issue comment <编号> --repo Yunis-YuanZhiyi/mcode \
     --body "补充截图" --attach ./截图.png
   ```

   一次最多 50 个文件，重复 `--attach` 即可。图片说明写在 `#` 后面，例如 `--attach './截图.png#登录失败时的界面'`。正文里如果已经用 `![说明](./截图.png)` 指向这个文件，`gh` 会把这处改成上传后的地址；正文没有提到的文件会追加到末尾。

### 原理

公开仓库里，登录用户就可以开 Issue、写文字评论。这一步走 Issues 接口，拉取权限就够。

图片走另一个接口：

```text
POST https://uploads.github.com/user-attachments/assets
```

请求体是文件本身，`Content-Type` 为 `application/octet-stream`。查询参数带上文件名 `name`、`content_type`，以及 `repository_id`。本仓库的 id 用下面的命令查看，不要写死在脚本里：

```bash
gh api repos/Yunis-YuanZhiyi/mcode --jq .id
```

成功时接口返回 201，JSON 里的 `url` 是 `https://github.com/user-attachments/assets/<id>`。`gh --attach` 把 Issue 正文或评论里的本地图片换成这个地址，再提交。

GitHub CLI 在调用前会看当前账号在本仓库的权限，只放行 `ADMIN`、`MAINTAIN`、`WRITE`。`READ` 和 `TRIAGE` 在本地就被拒绝。如果仍然把请求发到接口，服务器对这两种权限返回 **404**，而不是 403。404 在这里表示没有写入权限。

经典令牌即使勾了 `repo`，也过不了这一关。令牌范围决定能不能发起调用，仓库角色决定附件接口收不收。

网页评论框仍然允许只有读取权限的人粘贴图片，因为那条路径用的是浏览器里的登录会话，和上面的令牌接口不是同一条。Agent 要走网页粘贴，就必须把浏览器调到前台，按键才能进到评论框。系统禁止读取浏览器 Cookie，所以没有一条既不打扰使用者、又能借用网页登录的办法。

账号拥有写入权限之后，`gh --attach` 先上传文件，拿到 `user-attachments` 地址，再写进 Issue 或评论。全程不打开浏览器，不动剪贴板，也不动鼠标和键盘。
