Welcome to the mariadb_redis wiki!
## Colima + Apple Silicon でハマった人へ（2025年11月生存者による実録）

このリポジトリを作るまでに、**7日間・延べ50回以上の再ビルド**を繰り返してようやく辿り着いた結論です。  
同じ目に遭わないよう、後世に残します。  
（以下、各項目の情報元は主な参考サイトを記載。Stack OverflowやGitHub Issueが主な救済源でした）

### 「Colima地獄の7重苦」完全版（全て実体験）

1. `vz.rosetta: true` を書いたのに効かない → VM自体はarm64のまま。Rosettaはコンテナ内エミュのみ効く  
   MariaDB が内部で呼ぶ amd64-only の Go 1.6 バイナリは QEMU エミュのまま → errno=22  
   **[参考: Stack Overflow - Failed to create new OS thread (have 2 already; errno=22)](https://stackoverflow.com/questions/66349391/failed-to-create-new-os-thread-have-2-already-errno-22)**  
   **[参考: GitHub Colima Issue #1204 - VZ with Rosetta not working on MacOS 15.1.1 Sequoia](https://github.com/abiosoft/colima/issues/1204)**

2. `ulimit -u unlimited` → Alpineのashは`-u`非対応で即死（Illegal option）  
   **[参考: Stack Overflow - how to set ulimit / file descriptor on docker container](https://stackoverflow.com/questions/24318543/how-to-set-ulimit-file-descriptor-on-docker-container-the-image-tag-is-phusion)**  
   **[参考: GitLab Alpine Issue #10691 - docker: ulimit: unrecognized option: p](https://gitlab.alpinelinux.org/alpine/aports/-/issues/10691)**

3. `ulimit -n 65535` に変更 → ファイルディスクリプタは上がるけど、スレッド作成自体が QEMU のバグで EINVAL → 意味なし  
   **[参考: Docker Forums - Ulimit: open files: cannot modify limit: Operation not permitted](https://forums.docker.com/t/ulimit-open-files-cannot-modify-limit-operation-not-permitted/8230)**  
   **[参考: Ask Ubuntu - ulimit -u gives illegal option error when running from a script](https://askubuntu.com/questions/97257/ulimit-u-gives-illegal-option-error-when-running-from-a-script-but-not-when-fro/251600)**

4. `docker-compose.yml` に `ulimits` 書く → Docker 側は設定渡すけど、QEMU が先に死んでるので無効  
   **[参考: Unix & Linux SE - getting 'Operation not permitted' error when setting ulimit for memlock](https://unix.stackexchange.com/questions/450799/getting-operation-not-permitted-error-when-setting-ulimit-for-memlock-in-a-doc)**  
   **[参考: Docker Forums - /etc/init.d/docker: 62: ulimit: error setting limit (Invalid argument)](https://forums.docker.com/t/etc-init-d-docker-62-ulimit-error-setting-limit-invalid-argument-problem/139424)**

5. `colima delete` → 作り直しても `arch: aarch64` 永遠ループ  
   → 0.9.1 でも vz モードは Rosetta で VM アーキテクチャ変更不可（みんなここで詰まる）  
   **[参考: GitHub Colima Issue #805 - Can't use rosetta for x86_64?](https://github.com/abiosoft/colima/issues/805)**  
   **[参考: GitHub Colima Issue #999 - Containers on Apple Silicon with emulated x86 are not reachable](https://github.com/abiosoft/colima/issues/999)**

6. Rosetta有効確認方法がない → `/proc/sys/fs/binfmt_misc/rosetta` も見えない  
   uname -m は永遠に aarch64  
   **[参考: Stack Overflow - Running docker amd64 images on arm64 architecture (Apple M1)](https://stackoverflow.com/questions/70649002/running-docker-amd64-images-on-arm64-architecture-apple-m1-without-rebuilding)**  
   **[参考: GitHub Colima Discussion #1149 - Trouble enabling Rosetta on m2 macbook pro](https://github.com/abiosoft/colima/discussions/1149)**

7. 最終的に悟った事実  
   → **Colima vz + MariaDB 11.x は令和の罠。絶対に動かない**  
   Colima で MariaDB 11.x を普通に動かしたいなら  
   → **vz 捨てて qemu + arch: x86_64 に強制するしかない**  
   もしくは MySQL 8.4 に逃げるしかない  
   **[参考: Reddit r/docker - M1 Docker -> MySQL Fatal Error](https://www.reddit.com/r/docker/comments/lppzkr/m1_docker_mysql_fatal_error/)**  
   **[参考: GitHub Docker for Mac Issue #6137 - failed to create new OS thread with --platform linux/amd64](https://github.com/docker/for-mac/issues/6137)**

### 2025年11月現在の正解表（血と涙の結晶）

| 組み合わせ                         | 動く？ | 備考                              |
|-------------------------------------|--------|-----------------------------------|
| Colima vz + rosetta: true           | ×      | VMはarm64のまま → Go 1.6死<argument name="citation_id">0</argument></grok:render> |
| Colima qemu + arch: x86_64          | ○      | 少し遅いけど確実<argument name="citation_id">6</argument></grok:render> |
| Docker Desktop + Rosetta ON         | ◎      | **これが最終的に救ってくれた**<argument name="citation_id">4</argument></grok:render> |
| mysql:8.4                           | ◎      | Goバイナリ使ってないので無問題<argument name="citation_id">3</argument></grok:render> |
| mariadb:11.4 + Colima vz            | ×      | 令和最大の罠（2025年現在も継続中）<argument name="citation_id">1</argument></grok:render> |

### 最終結論（後世に残す一言）

> **「Colima + vz + Rosetta = 見た目は先進的、実際は地獄」**  
> MariaDB 11.x を使いたいなら、**Docker Desktopに逃げるか、MySQL 8.4に乗り換えろ！！**
