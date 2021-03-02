```
!yuki init <adminRoleId> <targetRoleId>
```

YukiChang を初期化します。既に初期化されている場合は再度初期化されます。

この操作は Discord サーバーの管理者権限が必要です。

## パラメータ

### adminRoleId

YukiChangを操作する役職。

### targetRoleId

YukiChangで集計する対象の役職。

## サンプル

```
User: !yuki init 1234567890 9876543210
YukiChang: サーバー <サーバー名> の初期設定が完了しました。
管理者役職: <adminRoleId>
集計対象役職: <targetRoleId>
```