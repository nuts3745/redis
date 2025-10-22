# Redis リポジトリ 完全理解ガイド

## 1. プロジェクト概要

### 基本情報
- **プロジェクト名**: Redis (Remote Dictionary Server)
- **現在のバージョン**: 8.0系
- **ライセンス**: トライライセンス (RSALv2/SSPLv1/AGPLv3)
  - Redis 7.2以前: BSD 3-Clause
  - Redis 7.4-7.8: RSALv2またはSSPLv1
  - Redis 8.0以降: RSALv2/SSPLv2/AGPLv3から選択可能

### プロジェクトの目的
Redisは、リアルタイムデータ駆動型アプリケーション開発者向けの、最速かつ最も機能豊富なキャッシュ、データ構造サーバー、ドキュメント/ベクトルクエリエンジンです。

### 主要なユースケース
- **キャッシング**: 複数の削除ポリシー、キー有効期限、ハッシュフィールド有効期限
- **分散セッションストア**: 柔軟なセッションデータモデリング
- **データ構造サーバー**: 低レベルデータ構造と高レベルセマンティクス
- **NoSQLデータストア**: キーバリュー、ドキュメント、時系列データ
- **検索・クエリエンジン**: ベクトル検索、全文検索、地理空間クエリ
- **イベントストア・メッセージブローカー**: キュー、ストリーム、Pub/Sub
- **GenAI向けベクトルストア**: RAG、セマンティックキャッシング、LLMメモリ
- **リアルタイム分析**: パーソナライゼーション、推薦、不正検知

---

## 2. ディレクトリ構造

```
/home/user/redis/
├── src/                    # 主要なソースコード（C言語、約197ファイル）
│   ├── commands/          # コマンド定義（JSON形式、600+コマンド）
│   ├── server.c           # メインサーバー実装 (309KB)
│   ├── module.c           # モジュールAPI実装 (604KB)
│   ├── redis-cli.c        # CLIクライアント (404KB)
│   ├── networking.c       # ネットワーク処理 (184KB)
│   ├── replication.c      # レプリケーション (210KB)
│   ├── cluster.c          # 新クラスター実装 (67KB)
│   ├── cluster_legacy.c   # レガシークラスター (259KB)
│   ├── sentinel.c         # 高可用性監視 (213KB)
│   ├── t_*.c              # データ型実装
│   │   ├── t_string.c    # 文字列型
│   │   ├── t_list.c      # リスト型
│   │   ├── t_set.c       # セット型
│   │   ├── t_hash.c      # ハッシュ型 (140KB)
│   │   ├── t_zset.c      # ソート済みセット型 (152KB)
│   │   └── t_stream.c    # ストリーム型 (196KB)
│   ├── rdb.c              # RDB永続化 (159KB)
│   ├── aof.c              # AOF永続化 (109KB)
│   ├── db.c               # データベース操作 (131KB)
│   ├── dict.c/h           # ハッシュテーブル実装
│   ├── sds.c/h            # Simple Dynamic Strings
│   ├── quicklist.c/h      # リスト用データ構造 (136KB)
│   ├── rax.c/h            # Radixツリー（Streams用）
│   ├── ziplist.c          # メモリ効率的なリスト (98KB)
│   ├── listpack.c         # Ziplist後継 (119KB)
│   ├── ebuckets.c/h       # 有効期限バケット (102KB)
│   ├── ae.c/h             # イベントループ
│   ├── bio.c/h            # バックグラウンドI/O
│   ├── acl.c              # アクセス制御 (127KB)
│   ├── config.c/h         # 設定管理 (154KB)
│   └── Makefile           # ビルド設定
│
├── modules/               # 組み込みモジュール
│   ├── redisbloom/       # Bloomフィルター、Cuckooフィルター
│   ├── redisearch/       # 検索・クエリエンジン
│   ├── redisjson/        # JSONデータ型
│   ├── redistimeseries/  # 時系列データ
│   └── vector-sets/      # ベクトルセット（ベータ）
│
├── deps/                  # 外部依存関係
│   ├── jemalloc/         # メモリアロケータ（Linux用）
│   ├── lua/              # Luaスクリプトエンジン（5.1）
│   ├── hiredis/          # Cクライアントライブラリ
│   ├── linenoise/        # コマンドライン編集
│   ├── hdr_histogram/    # レイテンシ測定
│   ├── fpconv/           # 浮動小数点変換
│   ├── fast_float/       # 高速浮動小数点解析
│   └── xxhash/           # 高速ハッシュアルゴリズム
│
├── tests/                 # テストスイート（Tcl）
│   ├── unit/             # ユニットテスト
│   │   ├── type/        # データ型テスト
│   │   ├── scripting/   # Luaスクリプトテスト
│   │   ├── cluster/     # クラスター機能テスト
│   │   └── ...
│   ├── integration/      # 統合テスト
│   ├── cluster/          # クラスター統合テスト
│   ├── sentinel/         # Sentinelテスト
│   ├── modules/          # モジュールテスト
│   ├── support/          # テストサポートファイル
│   ├── helpers/          # テストヘルパー
│   ├── test_helper.tcl   # メインテストフレームワーク
│   └── instances.tcl     # Redis インスタンス管理
│
├── utils/                 # ユーティリティスクリプト
│   ├── create-cluster/   # クラスター作成ツール
│   ├── generate-command-code.py      # コマンドコード生成
│   ├── generate-commands-json.py     # コマンドJSON生成
│   ├── gen-test-certs.sh             # TLS証明書生成
│   ├── install_server.sh             # サーバーインストール
│   ├── redis_init_script            # Init スクリプト
│   ├── systemd-redis_server.service # Systemd設定
│   └── ...
│
├── redis.conf             # デフォルト設定ファイル (112KB、約3000行)
├── redis-full.conf        # 全機能有効化設定ファイル (13KB)
├── sentinel.conf          # Sentinel設定ファイル (15KB)
├── Makefile               # トップレベルMakefile
├── README.md              # プロジェクト説明 (39KB)
├── CONTRIBUTING.md        # 貢献ガイド
├── LICENSE.txt            # ライセンス情報 (72KB)
├── SECURITY.md            # セキュリティポリシー
├── MANIFESTO              # Redisの設計哲学
└── 00-RELEASENOTES        # リリースノート
```

---

## 3. ビルドシステム

### ビルドの流れ
1. **トップレベルMakefile**: `src/`と`modules/`（オプション）のビルドを制御
2. **src/Makefile**: 実際のコンパイルを管理（約1100行）
3. **deps/Makefile**: 依存関係のビルド

### 重要なビルドフラグ

```bash
# 全データ構造（モジュール含む）でビルド
make BUILD_WITH_MODULES=yes

# TLSサポート
make BUILD_TLS=yes

# Rustツールチェーンの自動インストール（JSON用）
make INSTALL_RUST_TOOLCHAIN=yes

# 警告をエラーにしない
make DISABLE_WERRORS=yes

# デバッグビルド
make OPTIMIZATION=-O0

# サニタイザー
make SANITIZER=address    # アドレスサニタイザー
make SANITIZER=thread     # スレッドサニタイザー
make SANITIZER=undefined  # 未定義動作サニタイザー
make SANITIZER=memory     # メモリサニタイザー（clangのみ）

# Verbose ビルド
make V=1

# 並列ビルド
make -j $(nproc)

# 32bitビルド
make 32bit

# メモリアロケータ指定
make MALLOC=jemalloc
make MALLOC=libc
make MALLOC=tcmalloc

# Systemdサポート
make USE_SYSTEMD=yes
```

### デフォルト設定
- **最適化レベル**: `-O3` + LTO (Link Time Optimization)
  - Clang: `-flto`
  - GCC: `-flto=auto`
- **メモリアロケータ**:
  - Linux: jemalloc（フラグメンテーション削減）
  - その他: libc malloc
- **C標準**:
  - C11アトミック対応時: `-std=gnu11`
  - 非対応時: `-std=c99`
- **コンパイラフラグ**:
  - `-pedantic -Wall -W`
  - `-fno-omit-frame-pointer`（スタックトレース用）
  - ARM: `-funwind-tables`

### ビルド成果物
```bash
src/
├── redis-server      # メインサーバー
├── redis-cli         # CLIクライアント
├── redis-sentinel    # Sentinel（redis-serverへのシンボリックリンク）
├── redis-benchmark   # ベンチマークツール
└── redis-check-rdb   # RDB検証ツール
```

---

## 4. 主要なソースコードコンポーネント

### コアファイル（重要度順）

| ファイル | サイズ | 行数 | 説明 |
|---------|-------|------|------|
| `server.h` | 206KB | 5000+ | 主要な定義・構造体・関数宣言 |
| `server.c` | 309KB | 7000+ | メインサーバーロジック、イベントループ |
| `networking.c` | 184KB | 4500+ | クライアント接続、プロトコル処理 |
| `db.c` | 131KB | 3000+ | データベース操作、キー管理 |
| `replication.c` | 210KB | 5000+ | マスター・レプリカ同期 |
| `cluster.c` | 67KB | 1500+ | 新クラスター実装 |
| `cluster_legacy.c` | 259KB | 6000+ | レガシークラスター実装 |
| `sentinel.c` | 213KB | 5000+ | 高可用性監視、自動フェイルオーバー |
| `module.c` | 604KB | 14000+ | モジュールAPI実装 |
| `redis-cli.c` | 404KB | 9000+ | CLIクライアント |

### データ型実装

| ファイル | サイズ | 説明 |
|---------|-------|------|
| `t_string.c` | 78KB | 文字列型（SET/GET/INCR等）|
| `t_list.c` | 43KB | リスト型（LPUSH/RPOP等）|
| `t_set.c` | 42KB | セット型（SADD/SINTER等）|
| `t_hash.c` | 140KB | ハッシュ型（HSET/HGET等）|
| `t_zset.c` | 152KB | ソート済みセット（ZADD/ZRANGE等）|
| `t_stream.c` | 196KB | ストリーム型（XADD/XREAD等）|

### 永続化

| ファイル | サイズ | 説明 |
|---------|-------|------|
| `rdb.c` | 159KB | RDBスナップショット（保存・読込）|
| `aof.c` | 109KB | AOFログ（追記・リライト）|
| `rio.c/h` | - | 統一I/O抽象化 |

### データ構造

| ファイル | サイズ | 説明 |
|---------|-------|------|
| `sds.c/h` | 34KB | Simple Dynamic Strings |
| `dict.c/h` | 38KB | ハッシュテーブル |
| `adlist.c/h` | 14KB | 双方向リンクリスト |
| `quicklist.c/h` | 146KB | 圧縮リスト（ziplist連結）|
| `ziplist.c/h` | 106KB | メモリ効率的な連続リスト |
| `listpack.c/h` | 128KB | Ziplist改良版 |
| `intset.c/h` | 16KB | 整数セット |
| `rax.c/h` | 54KB | Radixツリー |
| `ebuckets.c/h` | 118KB | 有効期限バケット |

### システム・ユーティリティ

| ファイル | 説明 |
|---------|------|
| `ae.c/h` | イベント駆動ライブラリ |
| `ae_epoll.c` | Linux epoll実装 |
| `ae_kqueue.c` | BSD/macOS kqueue実装 |
| `ae_select.c` | selectフォールバック |
| `anet.c/h` | ネットワーキングヘルパー |
| `bio.c/h` | バックグラウンドI/O |
| `zmalloc.c/h` | メモリ管理（統計付き）|
| `acl.c` | アクセス制御リスト |
| `config.c/h` | 設定管理 |
| `latency.c/h` | レイテンシモニタリング |
| `slowlog.c/h` | スローログ |

---

## 5. データ構造とアルゴリズム

### 5.1 SDS (Simple Dynamic Strings)

Redisの基本文字列実装。C言語の`char*`の制約を克服。

**特徴**:
- O(1)長さ取得（長さを保持）
- バイナリセーフ（NULL文字を含められる）
- バッファオーバーフロー防止
- メモリ再割り当て削減

**実装**（`sds.h`）:
```c
typedef char *sds;

struct sdshdr8 {
    uint8_t len;        // 使用中の長さ
    uint8_t alloc;      // 割り当て済みサイズ（ヘッダーとNUL除く）
    unsigned char flags; // 型フラグ（下位3bit）
    char buf[];         // 実際のデータ
};

// 5つの型: sdshdr5, sdshdr8, sdshdr16, sdshdr32, sdshdr64
// 文字列サイズに応じて自動選択
```

**使用例**:
```c
sds s = sdsnew("Hello");           // 新規作成
s = sdscat(s, " World");           // 連結
size_t len = sdslen(s);            // O(1)長さ取得
sdsfree(s);                        // 解放
```

### 5.2 Dict (Hash Table)

高速ハッシュテーブル。Redisのハッシュ型、キー空間等で使用。

**特徴**:
- チェイン法による衝突解決
- インクリメンタルリハッシュ（段階的な拡張・縮小）
- 2のべき乗サイズ
- カスタムハッシュ関数・比較関数

**実装**（`dict.h`）:
```c
typedef struct dictEntry dictEntry;  // エントリ（不透明）
typedef struct dict dict;

typedef struct dictType {
    uint64_t (*hashFunction)(const void *key);
    void *(*keyDup)(dict *d, const void *key);
    void *(*valDup)(dict *d, const void *obj);
    int (*keyCompare)(dictCmpCache *cache, const void *k1, const void *k2);
    void (*keyDestructor)(dict *d, void *key);
    void (*valDestructor)(dict *d, void *obj);
    int (*resizeAllowed)(size_t moreMem, double usedRatio);
    // ...コールバック関数群
} dictType;
```

**リハッシュ**:
- 段階的に実行（サーバーブロック防止）
- 各操作時に1ステップ実行
- 古いテーブルと新しいテーブルを同時管理

### 5.3 Quicklist

リスト型の実装。Ziplistのリンクリスト。

**特徴**:
- Ziplist（連続メモリ）とLinked List（柔軟性）のハイブリッド
- ノード単位でLZF圧縮可能
- メモリとパフォーマンスのバランス

**構造**:
```
[ziplist] <-> [ziplist] <-> [ziplist] <-> [ziplist]
   ↑              ↑            ↑            ↑
各ノードは固定要素数のziplist（設定可能）
```

**設定**:
- `list-max-ziplist-size`: ノードあたりの最大サイズ/要素数
- `list-compress-depth`: 圧縮しないノード数（両端から）

### 5.4 Ziplist / Listpack

メモリ効率的な連続メモリリスト。小さいリスト・ハッシュ用。

**Ziplist** (`ziplist.c`):
- 連続メモリブロック
- 各エントリはエンコード済み（整数・文字列）
- 前エントリ長を保持（双方向走査可能）
- **問題点**: カスケード更新（連鎖的なメモリ再配置）

**Listpack** (`listpack.c`):
- Ziplistの改良版
- カスケード更新問題を解決
- より効率的なエンコーディング

### 5.5 Rax (Radix Tree)

基数木。Streams、キー空間探索等で使用。

**特徴**:
- 圧縮ノード（連続した単一子ノードをまとめる）
- メモリ効率的
- プレフィックス検索に最適

**構造例**:
```
"foo", "foobar", "footer"を格納

         ["foo"]
            |
         [t   b]
         /     \
    ("er")     ("ar")
      /          \
    []          []
```

### 5.6 Skiplist

ソート済みセット（Sorted Set）で使用。

**特徴**:
- 確率的バランス木
- O(log N) 挿入・削除・検索
- 範囲クエリに最適
- レベル: ランダムに決定（幾何分布）

**ソート済みセットの実装**:
- Skiplist + ハッシュテーブルの併用
- Skiplist: スコア順アクセス
- Dict: メンバー名からスコア検索

### 5.7 Intset

整数のみのセット。メモリ効率化。

**特徴**:
- ソート済み整数配列
- バイナリサーチ
- エンコーディング: int16_t, int32_t, int64_t
- アップグレード: 大きい整数追加時に自動拡張

### 5.8 Ebuckets (Expiry Buckets)

有効期限管理の新しいデータ構造。

**特徴**:
- 時間バケットでキーをグループ化
- 効率的な期限切れキーの検出
- アクティブ期限切れの最適化

---

## 6. テストシステム

### テストフレームワーク

**言語**: Tcl (Tool Command Language) 8.5+

**実行方法**:
```bash
# 全テスト実行
./runtest

# 特定のテストのみ
./runtest --single unit/type/string

# クラスターテスト
./runtest-cluster

# Sentinelテスト
./runtest-sentinel

# モジュールAPIテスト
./runtest-moduleapi

# TLS有効
./utils/gen-test-certs.sh
./runtest --tls

# タグフィルタリング
./runtest --tags -needs:repl

# 詳細出力
./runtest --verbose

# 外部サーバーに対してテスト
./runtest --host <host> --port <port>
```

### テストディレクトリ構造

```
tests/
├── unit/                    # ユニットテスト
│   ├── type/               # データ型テスト
│   │   ├── string.tcl
│   │   ├── list.tcl
│   │   ├── set.tcl
│   │   ├── hash.tcl
│   │   ├── zset.tcl
│   │   └── stream.tcl
│   ├── scripting/          # Luaスクリプト
│   ├── cluster/            # クラスター機能
│   ├── expire/             # 有効期限
│   ├── aofrw.tcl           # AOFリライト
│   ├── auth.tcl            # 認証
│   ├── acl.tcl             # ACL
│   └── ...
├── integration/            # 統合テスト
│   ├── replication.tcl
│   ├── block-repl.tcl
│   └── ...
├── cluster/                # クラスター統合テスト
├── sentinel/               # Sentinelテスト
├── modules/                # モジュールAPI テスト
└── support/                # テスト補助ファイル
```

### テストタグ

| タグ | 意味 |
|-----|------|
| `external:skip` | 外部サーバーでは実行不可 |
| `cluster:skip` | クラスターモードでは実行不可 |
| `large-memory` | 100MB以上のメモリ必要 |
| `tls:skip` | TLSモードでは実行不可 |
| `tsan:skip` | TSan下では実行不可 |
| `needs:repl` | レプリケーション必要 |
| `needs:debug` | DEBUGコマンド必要 |
| `needs:config-maxmemory` | maxmemory設定変更必要 |
| `needs:save` | SAVE/BGSAVE必要 |

### テスト実行結果
```bash
# 成功時
[ok]: Test unit/type/string (123 ms)

# 失敗時
[err]: Test unit/type/string
Expected '5' but got '6'
```

---

## 7. 設定システム

### 設定ファイル

**redis.conf** (112KB、約3000行)
- デフォルト設定
- 詳細なコメント付き
- すべての設定オプションを網羅

**redis-full.conf** (13KB)
- 全モジュール有効化
- 開発・テスト用

**sentinel.conf** (15KB)
- Sentinel用設定

### 主要な設定カテゴリ

#### 1. ネットワーク
```conf
# バインドアドレス
bind 127.0.0.1 -::1

# ポート（0=TCP無効）
port 6379

# TCPバックログ
tcp-backlog 511

# TCPキープアライブ
tcp-keepalive 300

# 保護モード
protected-mode yes

# TLS/SSL
tls-port 6380
tls-cert-file /path/to/redis.crt
tls-key-file /path/to/redis.key
```

#### 2. 一般設定
```conf
# デーモン化
daemonize no

# PIDファイル
pidfile /var/run/redis_6379.pid

# ログレベル（debug, verbose, notice, warning）
loglevel notice

# ログファイル
logfile ""

# データベース数
databases 16

# タイトル
proc-title-template "{title} {listen-addr} {server-mode}"
```

#### 3. スナップショット（RDB）
```conf
# 保存条件（秒数 変更数）
save 900 1      # 900秒で1回以上変更
save 300 10     # 300秒で10回以上変更
save 60 10000   # 60秒で10000回以上変更

# 保存失敗時の書き込み停止
stop-writes-on-bgsave-error yes

# RDB圧縮
rdbcompression yes

# チェックサム
rdbchecksum yes

# ファイル名
dbfilename dump.rdb

# ディレクトリ
dir ./
```

#### 4. AOF（Append Only File）
```conf
# AOF有効化
appendonly no

# ファイル名
appendfilename "appendonly.aof"

# fsync ポリシー
# - always: 毎コマンド（遅いが安全）
# - everysec: 毎秒（デフォルト、バランス型）
# - no: OS任せ（速いが危険）
appendfsync everysec

# リライト中のfsync
no-appendfsync-on-rewrite no

# 自動リライトトリガー
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb
```

#### 5. レプリケーション
```conf
# マスター指定
replicaof <masterip> <masterport>

# マスター認証
masterauth <master-password>

# レプリカ読み取り専用
replica-read-only yes

# レプリカ優先度
replica-priority 100

# 最小レプリカ数
min-replicas-to-write 3
min-replicas-max-lag 10
```

#### 6. セキュリティ
```conf
# パスワード認証
requirepass <password>

# ACL設定ファイル
aclfile /etc/redis/users.acl

# 危険なコマンド無効化
rename-command CONFIG ""
rename-command FLUSHDB ""
rename-command FLUSHALL ""
```

#### 7. メモリ管理
```conf
# 最大メモリ
maxmemory 2gb

# 削除ポリシー
maxmemory-policy noeviction
# 選択肢:
# - noeviction: エラーを返す
# - allkeys-lru: LRU削除（全キー）
# - volatile-lru: LRU削除（有効期限付きキー）
# - allkeys-random: ランダム削除（全キー）
# - volatile-random: ランダム削除（有効期限付きキー）
# - volatile-ttl: TTL短い順に削除
# - allkeys-lfu: LFU削除（全キー）
# - volatile-lfu: LFU削除（有効期限付きキー）

# LRU/LFU サンプル数
maxmemory-samples 5
```

#### 8. Lazy Free（非同期削除）
```conf
lazyfree-lazy-eviction no
lazyfree-lazy-expire no
lazyfree-lazy-server-del no
replica-lazy-flush no
```

#### 9. クライアント
```conf
# 最大クライアント数
maxclients 10000

# タイムアウト（0=無効）
timeout 0

# 出力バッファ制限
client-output-buffer-limit normal 0 0 0
client-output-buffer-limit replica 256mb 64mb 60
client-output-buffer-limit pubsub 32mb 8mb 60
```

#### 10. クラスター
```conf
# クラスターモード有効化
cluster-enabled yes

# クラスター設定ファイル
cluster-config-file nodes-6379.conf

# ノードタイムアウト
cluster-node-timeout 15000
```

### 動的設定変更

多くの設定は実行時に変更可能:
```bash
CONFIG SET maxmemory 2gb
CONFIG SET maxmemory-policy allkeys-lru
CONFIG REWRITE  # 設定ファイルに書き込み
```

---

## 8. アーキテクチャ

### 8.1 イベント駆動モデル

**イベントループ** (`ae.c/h`)

Redisはシングルスレッドのイベント駆動アーキテクチャ。

**I/O多重化**:
```
┌─────────────────────────────────┐
│      Redis Event Loop (ae.c)    │
├─────────────────────────────────┤
│  Platform-specific backend:     │
│  ├─ Linux:   ae_epoll.c         │
│  ├─ BSD:     ae_kqueue.c        │
│  ├─ Solaris: ae_evport.c        │
│  └─ Generic: ae_select.c        │
└─────────────────────────────────┘
```

**イベントタイプ**:
- **ファイルイベント**: ソケットI/O（読み込み/書き込み）
- **タイムイベント**: 定期タスク（cron）

**メインループ**（簡略化）:
```c
void aeMain(aeEventLoop *eventLoop) {
    while (!eventLoop->stop) {
        // 1. beforeSleep コールバック実行
        if (eventLoop->beforesleep != NULL)
            eventLoop->beforesleep(eventLoop);

        // 2. イベント待機・処理
        aeProcessEvents(eventLoop, AE_ALL_EVENTS|AE_CALL_AFTER_SLEEP);
    }
}
```

### 8.2 シングルスレッド + バックグラウンドスレッド

**メインスレッド**:
- コマンド実行
- クライアント管理
- レプリケーション

**バックグラウンドスレッド** (`bio.c`):
- AOFバッファのfsync
- ファイルクローズ
- Lazy Free（大きいオブジェクトの非同期削除）

```
┌──────────────────────────────────────┐
│         Main Thread                  │
│  ┌────────────────────────────────┐  │
│  │   Event Loop (ae)              │  │
│  │   - Client I/O                 │  │
│  │   - Command Processing         │  │
│  │   - Replication                │  │
│  └────────────────────────────────┘  │
└──────────────────────────────────────┘
              ↓ submit job
┌──────────────────────────────────────┐
│    Background I/O Threads (bio)      │
│  ┌────────────┬────────────┬───────┐ │
│  │ AOF fsync  │ File Close │ Lazy  │ │
│  │  Thread    │   Thread   │ Free  │ │
│  └────────────┴────────────┴───────┘ │
└──────────────────────────────────────┘
```

### 8.3 オブジェクトシステム

**redisObject** (`server.h`):
```c
typedef struct redisObject {
    unsigned type:4;        // データ型（5種類）
    unsigned encoding:4;    // エンコーディング
    unsigned lru:LRU_BITS;  // LRU時間 or LFU データ
    int refcount;           // 参照カウント
    void *ptr;              // 実際のデータへのポインタ
} robj;
```

**型とエンコーディング**:

| 型 | エンコーディング |
|---|---------------|
| String | raw, int, embstr |
| List | quicklist |
| Set | hashtable, intset |
| Hash | hashtable, listpack |
| Sorted Set | skiplist, listpack |

**kvobj** (Key-Value Object):
- robjの拡張
- キーとバリューを一緒に格納
- メモリレイアウト最適化

### 8.4 データベースアーキテクチャ

```
┌─────────────────────────────────────────┐
│            Redis Server                 │
├─────────────────────────────────────────┤
│  Database 0 (default)                   │
│  ┌─────────────────────────────────┐    │
│  │  KVStore (keys)                 │    │
│  │  ┌───────────────────────────┐  │    │
│  │  │  Dict (main dict)         │  │    │
│  │  │  - key -> value           │  │    │
│  │  └───────────────────────────┘  │    │
│  │  EStore (expiry)                │    │
│  │  ┌───────────────────────────┐  │    │
│  │  │  Ebuckets                 │  │    │
│  │  │  - key -> expiry time     │  │    │
│  │  └───────────────────────────┘  │    │
│  └─────────────────────────────────┘    │
│  Database 1...15                        │
└─────────────────────────────────────────┘
```

### 8.5 モジュールシステム

**動的モジュール** (`module.c`, `redismodule.h`):
- 実行時ロード
- 豊富なAPI（600KB以上）
- 新しいコマンド追加
- 新しいデータ型追加
- イベントフック

**組み込みモジュール**:
```
modules/
├── redisbloom/      # 確率的データ構造
│   ├── Bloom Filter
│   ├── Cuckoo Filter
│   ├── Count-Min Sketch
│   ├── Top-K
│   └── T-Digest
├── redisearch/      # 検索・クエリエンジン
│   ├── Full-text search
│   ├── Vector search
│   ├── Geospatial search
│   └── Aggregations
├── redisjson/       # JSON データ型
│   └── JSONPath support
├── redistimeseries/ # 時系列データ
│   ├── Downsampling
│   ├── Aggregations
│   └── Labels
└── vector-sets/     # ベクトルセット（ベータ）
    └── Semantic search
```

**モジュールロード**:
```conf
loadmodule /path/to/module.so [arg1 arg2 ...]
```

### 8.6 クラスターアーキテクチャ

**ハッシュスロット**:
- 16384スロット（0-16383）
- CRC16(key) % 16384
- ハッシュタグ: `{user:123}:session` → `user:123`で計算

**ノード通信**:
- ゴシッププロトコル
- Cluster Bus（別ポート、port+10000）
- PING/PONG、MEET、FAIL メッセージ

**トポロジ例**:
```
┌────────────┐  ┌────────────┐  ┌────────────┐
│  Master A  │  │  Master B  │  │  Master C  │
│ Slots:     │  │ Slots:     │  │ Slots:     │
│ 0-5460     │  │ 5461-10922 │  │ 10923-16383│
└────┬───────┘  └────┬───────┘  └────┬───────┘
     │               │               │
┌────┴───────┐  ┌────┴───────┐  ┌────┴───────┐
│ Replica A1 │  │ Replica B1 │  │ Replica C1 │
└────────────┘  └────────────┘  └────────────┘
```

### 8.7 永続化アーキテクチャ

**RDB (Redis Database)**:
- フルスナップショット
- COW (Copy-On-Write) + fork
- バックグラウンドセーブ

**AOF (Append Only File)**:
- コマンドログ
- 3つのfsyncポリシー
- バックグラウンドリライト（圧縮）

**混合永続化** (RDB+AOF):
- AOFリライト時にRDBスナップショットを埋め込む
- 高速起動 + 安全性

---

## 9. 設計思想

### MANIFESTOファイルより

**1. シンプルさ**:
- 複雑さは敵
- コードは読みやすく、変更しやすく
- 機能の数より質

**2. パフォーマンス**:
- 速度はKiller Feature
- インメモリ処理
- 効率的なデータ構造

**3. 柔軟性**:
- 多様なデータ型
- プログラマブル（Lua）
- 拡張可能（モジュール）

**4. メモリ効率**:
- エンコーディング最適化
- 小さいオブジェクトの特別扱い
- 共有オブジェクト

**5. 実用主義**:
- 完璧主義より実用性
- 80/20ルール
- 段階的な改善

### コーディング規約

**C言語スタイル**:
- K&Rスタイル
- 4スペースインデント
- 関数名: `camelCase`
- 変数名: `camelCase`
- 定数: `UPPER_CASE`

**コメント**:
```c
/* This is a multi-line comment
 * explaining the complex logic. */

// Short single-line comment
```

---

## 10. 学習の次のステップ

### 10.1 初心者向け

**ステップ1: Redisを動かす**
```bash
# ビルド
make

# 起動
./src/redis-server

# 別ターミナルでCLI
./src/redis-cli
> SET mykey "Hello"
> GET mykey
> INCR counter
> LPUSH mylist "item1"
> LRANGE mylist 0 -1
```

**ステップ2: データ型を学ぶ**
- String: `t_string.c`を読む
- List: `t_list.c`と`quicklist.c`
- Hash: `t_hash.c`
- Set: `t_set.c`
- Sorted Set: `t_zset.c`

**ステップ3: 設定を理解する**
- `redis.conf`を読む
- 永続化オプション（RDB vs AOF）
- メモリ管理（maxmemory, eviction）

### 10.2 中級者向け

**コアメカニズム**:
1. **イベントループ**: `ae.c`の`aeMain()`から読む
2. **コマンド処理**: `server.c`の`processCommand()`
3. **ネットワーキング**: `networking.c`
4. **データベース操作**: `db.c`

**データ構造深掘り**:
1. **Dict**: `dict.c`のリハッシュアルゴリズム
2. **SDS**: `sds.c`のメモリ管理
3. **Quicklist**: `quicklist.c`の圧縮戦略

**永続化メカニズム**:
1. **RDB**: `rdb.c`の`rdbSave()`
2. **AOF**: `aof.c`の`feedAppendOnlyFile()`
3. **リライト**: `rewriteAppendOnlyFileBackground()`

### 10.3 上級者向け

**レプリケーション**:
1. `replication.c`のプロトコル
2. PSYNC（部分再同期）の仕組み
3. レプリケーションバックログ

**クラスター**:
1. `cluster.c`の新実装
2. `cluster_legacy.c`のレガシー実装
3. スロット管理、リシャーディング

**モジュールAPI**:
1. `module.c`の実装
2. `redismodule.h`のAPI
3. 実際のモジュール作成

**高可用性**:
1. `sentinel.c`の監視ロジック
2. フェイルオーバー手順
3. クォーラム計算

### 10.4 コントリビューター向け

**準備**:
1. `CONTRIBUTING.md`を熟読
2. GitHubのIssuesを確認
3. 開発環境セットアップ

**コマンド追加の流れ**:
1. `src/commands/*.json`にコマンド定義追加
2. 実装関数を適切なファイルに追加
3. `server.h`に関数宣言追加
4. `utils/generate-command-code.py`実行
5. テスト追加（`tests/unit/`）
6. ドキュメント作成

**テストの書き方**:
```tcl
# tests/unit/type/mytype.tcl
start_server {tags {"mytype"}} {
    test "MYCOMMAND basic usage" {
        r mycommand arg1 arg2
    } {expected result}

    test "MYCOMMAND error handling" {
        catch {r mycommand invalid} err
        assert_match "*ERR*" $err
    }
}
```

**コードレビューポイント**:
- メモリリーク（Valgrind）
- エッジケース
- エラーハンドリング
- ドキュメント
- テストカバレッジ

### 10.5 推奨リソース

**公式ドキュメント**:
- https://redis.io/docs/
- https://redis.io/commands/
- https://redis.io/topics/

**ソースコード内ドキュメント**:
- `README.md`
- `CONTRIBUTING.md`
- `MANIFESTO`
- `src/`内のコメント

**コミュニティ**:
- GitHub Issues/Discussions
- Redis Discord
- Stack Overflow

---

## 11. 重要なファイルクイックリファレンス

### コア
- `server.h` - 主要な定義・構造体
- `server.c` - メインサーバーロジック
- `networking.c` - I/O処理
- `db.c` - データベース操作

### イベント
- `ae.c/h` - イベントループ
- `ae_epoll.c` - Linux実装
- `ae_kqueue.c` - BSD/macOS実装

### データ構造
- `sds.c/h` - 動的文字列
- `dict.c/h` - ハッシュテーブル
- `adlist.c/h` - リンクリスト
- `quicklist.c/h` - 圧縮リスト
- `rax.c/h` - Radixツリー
- `intset.c/h` - 整数セット
- `ziplist.c/h` - 連続メモリリスト
- `listpack.c/h` - Ziplist後継

### データ型
- `t_string.c` - String型
- `t_list.c` - List型
- `t_set.c` - Set型
- `t_hash.c` - Hash型
- `t_zset.c` - Sorted Set型
- `t_stream.c` - Stream型

### 永続化
- `rdb.c/h` - RDBスナップショット
- `aof.c/h` - AOFログ
- `rio.c/h` - I/O抽象化

### レプリケーション
- `replication.c` - マスター・レプリカ

### クラスター
- `cluster.c/h` - 新クラスター
- `cluster_legacy.c/h` - レガシー実装

### 高可用性
- `sentinel.c` - Sentinel実装

### モジュール
- `module.c` - モジュールAPI実装
- `redismodule.h` - モジュールAPI定義

### ユーティリティ
- `zmalloc.c/h` - メモリ管理
- `bio.c/h` - バックグラウンドI/O
- `latency.c/h` - レイテンシモニタリング
- `slowlog.c/h` - スローログ
- `acl.c` - アクセス制御

### クライアント
- `redis-cli.c` - CLIクライアント
- `redis-benchmark.c` - ベンチマーク

---

## 12. まとめ

このガイドでは、Redisリポジトリの全体像を包括的に説明しました。

**学習した主要トピック**:
- ✅ プロジェクト概要とライセンス
- ✅ ディレクトリ構造（src、modules、deps、tests、utils）
- ✅ ビルドシステム（Makefile、ビルドフラグ）
- ✅ 主要なソースファイル（197個のCファイル）
- ✅ データ構造（SDS、Dict、Quicklist、Rax等）
- ✅ テストシステム（Tclベース）
- ✅ 設定システム（redis.conf、3000行）
- ✅ アーキテクチャ（イベント駆動、シングルスレッド）
- ✅ 設計思想（シンプルさ、パフォーマンス、柔軟性）
- ✅ 学習パス（初心者→上級者）

**次のアクション**:
1. 実際にビルドして動かす
2. 簡単なコマンド（SET/GET）の処理を追跡
3. 興味のあるデータ構造を深掘り
4. テストを書いて実行
5. 小さな機能追加やバグ修正にチャレンジ

Redisのコードベースは大きいですが、適切にモジュール化されており、段階的に学習できます。このガイドを参照しながら、実際のコードを読み、実験を重ねることで、Redisの深い理解が得られるでしょう。

**Happy Coding!** 🚀
