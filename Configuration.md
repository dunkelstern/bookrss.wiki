
Place a configuration file in the format of your liking in one of these places:

- `~/.config/bookrss.{toml,json,yaml}`
- `~/.bookrss.{toml,json,yaml}`
- `/etc/bookrss.{toml,json,yaml}`

Example config in toml format:

```toml
[server]
workers = 4
log = "normal"
template_dir = "./templates/"
address = "127.0.0.1"
port = 8000
secret_key = "<secret_key>"

[database]
url = "./data/db.sqlite"

[path]
data_path = "./data/"
external_url = "http://127.0.0.1:8000"

[audible]
activation_bytes = "<audible_activation_bytes_hex>"

[server.limits]
forms = 32768
```

- To generate a secret key use the following command: `openssl rand -base64 32`
- To fetch your audible activation bytes see https://github.com/pkillnine/audible-activator-robobrowser

You may skip the `[audible]` section if you do not plan to import `aax` or `aa` files.