# iHRM Postman 接口测试

本仓库保存 iHRM 人力资源管理系统的 Postman 接口测试资源，覆盖登录和员工新增、查询、修改、删除等完整 CRUD 流程。

## 测试集合

- `iHRM_修订断言.postman_collection.json`：单名员工的完整 CRUD 测试。
- `iHRM_数据驱动_员工CRUD_修订断言.postman_collection.json`：基于 CSV 的三名员工 CRUD 测试。

新增员工接口会返回 `data.id`，后续查询、更新及删除请求自动提取并使用该 ID，避免以工号或手机号错误关联。

## 文件说明

| 路径 | 说明 |
| --- | --- |
| `iHRM_本地数据驱动环境.postman_environment.json` | 本地环境，默认服务地址为 `http://localhost:8090` |
| `data/ihrm_employee_crud_3.csv` | 三名员工的数据驱动测试数据 |
| `report/` | Newman / Allure 测试报告 |

## 使用方式

1. 启动本地 iHRM 服务，确保前端访问地址为 `http://localhost:8090`。
2. 在 Postman 中导入集合和 `iHRM_本地数据驱动环境.postman_environment.json`。
3. 单接口集可直接运行；数据驱动集合在 Runner 中选择 `data/ihrm_employee_crud_3.csv`。

数据驱动流程会在每轮末尾删除刚新增的员工，避免重复执行时产生重复数据。

## 已验证结果

使用 Newman + Allure 执行：单员工流程 7 个请求、34 条断言通过；三轮数据驱动流程 21 个请求、102 条断言通过。
