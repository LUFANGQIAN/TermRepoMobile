# TermRepo Mobile API 契约

> 说明：以下为移动端首版建议契约，后续可根据后端实现细化字段。

## 1. 订阅与鉴权

### 1.1 订阅入口

- 形式：`apiBaseUrl + token` 的订阅链接，或二维码。
- 作用：让 App 拉取词库快照并绑定账号。

### 1.2 关键鉴权头

- `Authorization: Bearer <token>`

## 2. 词库同步

### 2.1 获取词库快照

- `GET /api/v1/sync/snapshot/export`

### 2.2 导入词库快照

- `POST /api/v1/sync/snapshot/import`
- 请求体建议：

```json
{
  "mode": "merge",
  "snapshot": {
    "version": 1,
    "exportedAt": "2026-05-12T10:00:00.000Z",
    "terms": []
  }
}
```

## 3. 学习进度

### 3.1 获取今日待复习列表

- `GET /api/v1/study/due`

返回内容建议包含：

- `items[]`
- `total`
- `dueToday`
- `overdue`

### 3.2 提交复习结果

- `POST /api/v1/study/review`

请求体建议：

```json
{
  "termKey": "router",
  "result": "good",
  "reviewedAt": "2026-05-12T10:00:00.000Z",
  "durationMs": 4200
}
```

### 3.3 查询统计

- `GET /api/v1/study/stats`

建议返回：

- 总词数
- 今日待复习
- 已掌握数量
- 连续学习天数
- 最近同步时间

### 3.4 重置单词进度

- `POST /api/v1/study/reset`

作用：在管理端或 App 内将某个词条恢复到初始状态。

## 4. 管理端展示

建议在管理端至少展示：

- 订阅 token
- 订阅链接
- 二维码
- 总词数
- 今日待复习
- 掌握率
- 最近同步时间

## 5. 错误约定

- `401xx`：鉴权失败
- `403xx`：权限不足
- `404xx`：资源不存在
- `409xx`：重复或冲突
- `413xx`：超过词条或内容限制
- `500xx`：服务端异常

