### 分支用途

| 分支名 | 分支定位 | 描述 | 权限控制 |
| ------ | -------- | ---- | -------- |
| master | 发布分支 | Master 只接受来自release测试通过后的合并，应处于随时可发布的状态，用于对外发布正式版本。 | Masters允许merge |
| develop | 主开发分支 | 不可以在develop分支push代码，应新建feature/xxx进行需求开发。需求功能开发完成后通过merge request合并到develop分支。 | Masters允许merge |
| release和release/* | 提测分支 | 根据项目进度约定，在指定时间或完成迭代节点时由develop分支切出。release分支只能修改bug以及打包配置，不应该新增任何需求与功能。测试通过后合并回master和develop分支。 | Develper可直接push |
| feature/* | 需求开发分支 | 针对每一项需求，新建feature分支，如feature/user_login，用于开发用户登录功能。需求、功能完成后合并回develop分支。 | Develper可直接push |
| fix/* | 缺陷修复分支 | 经QA测试产生的bug，应该在修复目标分支上新建fix/*分支进行修复，修复完成后合并回目标分支。 | Develper可直接push |

### 分支命名规则，数字为tapd上的id
- 需求分支：feature/2545454_some_test_story
- feature分支用于处理需求，应该根据需求在tapd中的story id进行命名


- 纯数字的分支命名有时候会难以快速索引

- 我们允许在分支命名上增加下划线并配合1到3个单词来组成可读性更高的命名(可选)

- 单词间以下划线连接并全部使用小写字符



### 缺陷修复分支(fix)命名规则
- 修复分支：fix/2545454
- 与需求开发分支(feature)类似，不同的是fix分支使用的是Tapd上缺陷的bug id。
