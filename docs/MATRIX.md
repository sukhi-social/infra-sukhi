<!-- SPDX-License-Identifier: AGPL-3.0-or-later -->
# sukhi-matrix を箱に入れる(sukhi.social)

マージの前に、次を順に済ませる。どれかが欠けたまま適用すると、起動に失敗して戻る。
secret が無いと **gateway も起動しない**。

1. **image**: sukhi-matrix の `image` workflow が出した tag と digest を `overlays/dev/sukhi-matrix.container` の `Image=` に書く。
2. **箱の検証**: sukhi-setup の `SIGNER_RE` が sukhi-matrix の workflow を通す版に、箱のスクリプトを更新する。
3. **ディレクトリ**(ユーザー sukhi): `mkdir -p ~/sukhi-matrix/postgres ~/sukhi-matrix/media`
4. **secret**(ユーザー sukhi)。値は画面にも履歴にも残さない:

       db=$(openssl rand -hex 32)
       printf %s "$db" | podman secret create matrix_db_pass -
       printf 'ecto://matrix:%s@sukhi-matrix-postgres/sukhi_matrix' "$db" | podman secret create matrix_database_url -
       openssl rand -hex 32 | tr -d '\n' | podman secret create matrix_client_secret -
       unset db

5. **適用**: いつもの同期。
6. **nginx**(`server_name sukhi.social` の 8443 の server、`location /` の上)。`/_sukhi/` は外に出さない。

       location ~ ^/(_matrix|\.well-known/matrix)/ {
           proxy_pass http://127.0.0.1:8008;
           proxy_set_header Host $host;
           proxy_set_header X-Forwarded-Proto https;
       }

## 確かめる

    curl https://sukhi.social/_matrix/client/versions
    curl https://sukhi.social/_matrix/client/v1/auth_metadata   # 503 なら introspection か issuer

## 残っていること

- rate limit は sukhi-matrix に無い。nginx で足す。
- federation はまだ無い。
- DB と media のバックアップは未設定。サーバーの署名鍵は DB にある。
- sukhi-matrix から `https://sukhi.social/` への POST が Anubis を通るかは、箱で確かめる。

## loka(application service)

loka が `@shiro_kodama` と `@musubi_kodama` として話す。**unit の変更をマージする前に**、箱(ユーザー sukhi)で次を済ませる。

    mkdir -p ~/sukhi-matrix/appservices
    cat > ~/sukhi-matrix/appservices/loka.json <<'JSON'
    {"id": "loka", "url": null, "sender_localpart": "loka_bot",
     "namespaces": {"users": [{"exclusive": true, "regex": "@(shiro_kodama|musubi_kodama):sukhi\\.social"}]}}
    JSON
    openssl rand -hex 32 | tr -d '\n' | podman secret create matrix_loka_as_token -
    openssl rand -hex 32 | tr -d '\n' | podman secret create matrix_loka_hs_token -

`matrix_loka_as_token` と同じ値を、ユーザー loka の secret `matrix_as_token` にも入れる(値は画面に出さず、パイプで渡す)。
`url` が null なので、sukhi-matrix から loka へは何も送らない。

