> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `pg_partman` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `pg_partman/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# pg_partman — Windows x64

[日本語](README_ja.md) | English

pgextwin distributes **unofficial Windows x64 binaries** of [pg_partman](https://github.com/pgpartman/pg_partman). pg_partman maintains time- and ID-based partitions.

## Downloads and compatibility

Get the [latest published Release](https://github.com/pgextwin/pg_partman/releases/latest), or [browse all Releases](https://github.com/pgextwin/pg_partman/releases). Published PostgreSQL **14–18** packages appear in the [pgextwin catalog](https://pgextwin.github.io/website/en/). Select the ZIP matching your PostgreSQL major. PostgreSQL 14 community support ends November 12, 2026.

## Installation

1. Back up the relevant installation and review the [upstream setup instructions](https://github.com/pgpartman/pg_partman).
2. Stop PostgreSQL before replacing files. Extract the matching ZIP and place the files from lib/ and share/extension/ into the corresponding PostgreSQL directories.
3. Release v5.5.0-windows.1 contains SQL functionality only. The newer v5.5.0-windows.2 also includes the optional pg_partman_bgw.dll background worker. The SQL functionality does not require preload. To use the background worker, follow upstream instructions for shared_preload_libraries, pg_partman_bgw.dbname, pg_partman_bgw.role, pg_partman_bgw.interval and restart PostgreSQL.
4. Start PostgreSQL after configuring the package and run CREATE EXTENSION pg_partman; in each database that needs it.

Use the Release's SHA256SUMS.txt to verify downloads. SPDX SBOMs, vulnerability reports and signed attestations may be supplied with the Release. Test in a non-production environment first.

## License

For SQL/API usage and limitations, consult [upstream pg_partman](https://github.com/pgpartman/pg_partman). pgextwin is independent from the upstream authors. The included license notices apply.
