# [AI Coding 探索]新增支持Prompt版本标识
## 1. 背景与目标
探域（ShopCopilot）已经接入罗盘SDK并通过PromptHub拉取Prompt，每周执行2w+次。目前用户有AB Test诉求，目前平台Prompt仅提供Propmt Version进行标识，无法满足用户平台使用时的环境区分以及SDK获取不同环境版本的Prompt的便利性。

### 当前现状
1. 用户无法在使用平台准确识别应用在不同环境的Prompt版本
2. 用户在特定环境（生产/测试）中拉取prompt时，需要通过指定Prompt Version 获取特定版本的prompt，在prompt升级版本后，必须修改SDK的获取Prompt时的Prompt Version，才能获取目标版本的Prompt

### 目标
需要支持在Prompt提交版本时，标识版本标签，以便：
1. 业务在使用平台时，可以明确识别当前应用在不同环境的Prompt版本
2. 业务使用SDK具体环境获取Prompt时，无需关心Prompt版本如何调整，只需要通过固定的版本标识获取即可，以减少业务代码改动

## 2. 需求明细
### 2.1 支持在平台为Prompt版本增加标识
#### 2.1.1提交版本支持新增标识

入口设计：提交新版本 > 步骤二确认版本信息时，新增版本标识表单项
- 标题：版本标识
- 标题 info：“标记版本特性，可通过标识在SDK拉取Prompt特定版本”
- 表单控件：使用下拉列表，支持搜索、新建自定义标识，展示平台预设标识和自定义标识项
  1. 下拉列表展示的是当前空间下的全部版本标识，其中有平台预设的标识以及用户自定义的标识，展示顺序按照先平台预设标识后用户自定义标识，用户自定义标识按照添加时间从早到晚
    1. 下拉列表的每个选项需要展示标识key以及目前当前标识应用的Prompt版本号
    2. 平台预设标识有「production」「beta」「test」
  2. 支持输入关键字进行搜索，模糊搜索命中关键字的标识名称，搜索范围同空间下的版本标识
  3. 自定义标识新建方式：在下拉列表下方提供添加自定义标识的按钮，点击后在同一区域提供标识的输入框，输入框右侧有添加按钮，点击后完成自定义标识添加。自定义标识添加完成后，该空间下的所有PromptKey的所有版本，都可以选到该标识。
    1. 自定义标识格式要求：只允许输入数字、下划线、英文，不超过50个字符，不允许重名
    2. 已添加的标识不允许删除、变更，否则SDK拉取会有问题
  4. 选择标识：支持多选，最多可选择20个标识
    1. 数量限制：所选超过20个标识时，其余标识置灰无法点击
    2. 打标限制：同一个标识，只允许存在于同一个Prompt Key下的某一个版本上，以最后打上该标签为准
    3. 用户提示：如果同一个标识，已经打在同PromptKey的另一个版本上，则在用户选择该标识时，需要提示用户“所选标识{{标识名称}}已在当前 Prompt 其他版本生效。提交成功后，标识将仅在当前版本生效”

**交互原型参考：**
1. ![提交新版本信息时，增加版本标识](https://lf3-static.bytednsdoc.com/obj/eden-cn/flzalieh7nupqnupibps/prompt-version-labeling/1.png)
2. ![版本标识的下拉列表](https://lf3-static.bytednsdoc.com/obj/eden-cn/flzalieh7nupqnupibps/prompt-version-labeling/2.png)
3. ![新增自定义版本标识](https://lf3-static.bytednsdoc.com/obj/eden-cn/flzalieh7nupqnupibps/prompt-version-labeling/3.png)


#### 2.1.2 已有版本支持标识变更
1. 版本记录可见版本标识：版本记录信息新增打上的版本标识
  1. 默认展示前3个标识，无法展示的用略缩图标展示，hover到略缩图标上，弹窗展示其余所有的标识
2. 版本标识修改：版本记录>版本标识信息，默认展示修改icon，hover上去展示Tooltip：“修改版本标识”，点击展示修改标识弹窗，弹窗设计如下
  1. 弹窗标题：修改版本标识
  2. 表单支持进行版本标识的修改，表单项交互与提交版本支持新增标识一致，默认填入当前版本已经存在的所有版本标识了；

**交互原型参考：**
1. ![版本记录可见版本标识](https://lf3-static.bytednsdoc.com/obj/eden-cn/flzalieh7nupqnupibps/prompt-version-labeling/4.png)
2. ![版本标识修改弹窗](https://lf3-static.bytednsdoc.com/obj/eden-cn/flzalieh7nupqnupibps/prompt-version-labeling/5.png)

### 2.2 SDK支持基于版本标识拉取特定版本Prompt
- 使用方式：
在扣子罗盘中提交 Prompt 版本时，如果设置了版本标识，即可在 SDK 中通过GetPrompt方法指定prompt_key和label来获取该版本的 Prompt 详细信息。

- 要求说明：
1. Version参数优先级高于Label。 例如 Prompt 提交了两个版本（0.0.1 和 0.0.2），其中 0.0.2 版本添加了production标识，以下代码最终会获取 0.0.1 版本 prompt，而不是production标识对应的 0.0.2 版本。
2. Version和Label参数均为空时，会获取最新提交版本的 prompt。
