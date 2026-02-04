# pi-giftcard
pi giftcard 

# Pi Gift Code System (PHP + InfinityFree)

## 概要
Pi Network の認証・決済と連動したギフトコード販売システム。

## 主な機能
- Pi SDK 認証（username + accessToken）
- Pi 決済（createPayment → サーバー検証）
- ギフトコード発行（PIN + 有効期限）
- メール送信（PHPMailer）
- PIN 入力による利用処理
- 管理画面（会員・ギフト履歴）

## 技術構成
- PHP 7.x
- MySQL（InfinityFree）
- PHPMailer
- Pi Network REST API

## ディレクトリ構造
（ここに public_html の構造を貼る）

## 今後の拡張予定
- QR コード化
- 期限切れ通知
- ギフトコードの譲渡
