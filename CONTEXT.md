# CONTEXT

## 同步规则

- `template/cover/AGENTS.md` 必须时刻保持与根目录 `AGENTS.md` 逐字一致。
- `.agents/skills/dev-guidelines/SKILL.md` 的「规范原文」一节用外层代码块（围栏为四个反引号加 `markdown`）嵌套根目录 `AGENTS.md` 全文；代码块内的内容必须时刻保持与根目录 `AGENTS.md` 逐字一致，外层围栏本身不属于原文，标题层级也不得为嵌套而改动。
- 每次修改根目录 `AGENTS.md` 后，须将相同内容同步到 `template/cover/AGENTS.md`，并替换 `.agents/skills/dev-guidelines/SKILL.md` 代码块内的原文（保留外层围栏与技能自身的适配说明不动）。
- 若根目录 `AGENTS.md` 原文将来包含四个或更多连续反引号，外层围栏须加长到超过原文中最长的反引号串，避免代码块被提前闭合。

## Actions 引用规则

- **本仓库**引用自己的 composite action：一律用相对路径，例如 `uses: ./actions/purge-cdn`。
- **外仓库**引用本仓库 action：一律用绝对路径 + `@main`，例如 `uses: umfe/res/actions/purge-cdn@main`。
- 不要使用 `@v1` 等 tag 形式；本仓库不为 action 单独打版本 tag，外仓固定 pin `@main`。

## Actions 构建规则

- `actions/` 下每个 action 的源码是 `index.ts`，编译产物是同目录的 `index.js`。
- 改动任何 `actions/*/index.ts` 后，**必须**运行 `npm run build:actions` 重新编译，再一起提交源码和产物。
- 产物 `index.js` 提交进 git（action 运行时直接 `node index.js`，不依赖 tsx/tsc）。
- 编译配置：`actions/tsconfig.json`（放在 `actions/` 下并用默认文件名，编辑器 TS server 会自动关联，避免误报 `process`/`node:` 找不到）。
