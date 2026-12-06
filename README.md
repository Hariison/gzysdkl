# 果张云的圣诞树

一棵会发光的粒子圣诞树。挂上 17 张照片，点树顶的星星洒金粉，散开成一朵定格的烟花。

页面是只读的：没有上传、没有编辑入口，打开就能看，不能改。

## 上传到 GitHub Pages

1. 在 GitHub 新建一个仓库，比如 `xmas`（Public 或 Private 都可以，但私有仓库用 Pages 需要付费账户）。

2. 把本目录下**所有文件**推到仓库根目录，`index.html` 必须在根目录：

   ```
   git init
   git add .
   git commit -m "圣诞树"
   git branch -M main
   git remote add origin https://github.com/你的用户名/xmas.git
   git push -u origin main
   ```

   也可以用网页版「Add file → Upload files」把文件拖进去，注意 `assets/` 文件夹要一起拖。

3. 仓库页面 → Settings → Pages → Build and deployment → Source 选 **Deploy from a branch**，Branch 选 `main`、目录选 `/ (root)`，保存。

4. 等一两分钟，访问 `https://你的用户名.github.io/xmas/`。

## 文件说明

- `index.html`：入口，照片和祝福语内嵌在里面，7.08 MB
- `assets/`：字体分片 94 个、手势 wasm 与模型 3 个 `.lzma`（点「手势」时才下载）、脚本 2 个；文件名带内容哈希，可长期缓存
- `.nojekyll`：告诉 GitHub Pages 不要用 Jekyll 处理，别删
- `README.md`：就是这份说明

所有资源都是 `./assets/...` 相对路径，放仓库子路径下也能正常跑。

## 注意事项

- 首次打开要下载约 7 MB，网速慢会先白屏几秒
- 「手势」需要摄像头权限，浏览器只在 **HTTPS** 下给权限，GitHub Pages 自带 HTTPS 没问题
- 微信里打开可能被拦成文件，让对方点右上角「在浏览器打开」
- 页面自身改不了内容，换照片或祝福语要重新导出礼物文件再生成一份