# Set up GalleryKit with a coding agent

```sh
claude "Set up https://github.com/hletrd/gallerykit by following its docs/agent-quickstart.md"
```

Start it in an empty folder. Codex and other coding agents take the same text.

## For the agent

- Check that `git`, `node` (24 or newer), `npm`, `openssl` and `mysql` exist and that MySQL 8.0 or newer is running (`mysqladmin ping`). If something is missing, tell the user and ask before you install it. If not, carry on without asking.
- Ask before you create the database. If the MySQL root account needs a password or sudo, ask the user to run that block in their own terminal.
- Generate the three secrets yourself and keep them in `apps/web/.env.local`. Do not print them; tell the user that the admin password is in that file.
- Follow [Steps](#steps) and stop there. With the server running, the last command should print:

  ```text
  200
  ```

- Show the user the real output, say whether it matches, and list what you installed and where.

## What to ask for next

- "Change the title and the footer of my gallery." The agent edits `apps/web/src/site-config.json`.
- "Set up the Docker deployment on my Linux server." See [Docker deployment](../README.md#docker-deployment).
- "Stop the server and delete the database."

## Steps

Get the app and its config files:

```bash
git clone https://github.com/hletrd/gallerykit.git
cd gallerykit
npm install
cp apps/web/.env.local.example apps/web/.env.local
chmod 600 apps/web/.env.local
cp apps/web/src/site-config.example.json apps/web/src/site-config.json
```

Fill in the secrets without printing them, then create the database and its user. On Ubuntu and Debian use `sudo mysql` instead of `mysql -uroot -p`:

```bash
E=apps/web/.env.local
for v in DB_PASSWORD:16 ADMIN_PASSWORD:16 SESSION_SECRET:32; do
  sed -i.bak "s|^${v%:*}=.*|${v%:*}=$(openssl rand -hex ${v#*:})|" "$E"
done
rm "$E.bak"
P=$(sed -n 's/^DB_PASSWORD=//p' "$E")
mysql -uroot -p <<SQL
CREATE DATABASE gallerykit CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'gallerykit'@'localhost' IDENTIFIED BY '$P';
GRANT ALL PRIVILEGES ON gallerykit.* TO 'gallerykit'@'localhost';
SQL
MYSQL_PWD=$P mysql -ugallerykit gallerykit -e "SELECT 1"
```

The login in the last line is needed. Without it, and again after each restart of MySQL, the app stops with an error about `caching_sha2_password`. Create the tables:

```bash
npm run init --workspace=apps/web
```

Start the server in the background and wait for the homepage. The first request takes longer because the page is compiled:

```bash
npm run dev
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3000/en
```

Tell the user to open http://localhost:3000/en/admin and to look through Settings before the first upload, above all GPS stripping and output sizes. GPS stripping can't be changed once a photo exists.
