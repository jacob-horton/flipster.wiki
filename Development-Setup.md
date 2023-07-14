# 1. Cloning the repo
Using SSH (Recommended):
```bash
git clone git@github.com/jacob-horton/flipster
```

Using HTTP:
```bash
git clone https://github.com/jacob-horton/flipster
```

---

# 2. Pre-commit hooks (optional)
There are CI checks in place to ensure your code is formatted correctly, as per `make format`. There is a [pre-commit](https://pre-commit.com/) configuration file included which makes it easy to format your code.

To use this, install `pre-commit` through `pip` (or `brew`):
```bash
pip install pre-commit
```

Then install the hook for this repo using:
```bash
pre-commit intall
```

---

# 3. Set up the environment
All secrets and user specific configuration is stored in the `.env` file. The `.env.example` file is set up to work by default, but **should not be used in production** as it has insecure credentials. However, this is fine for a development environment where security is not a concern

To use the `.env.example` file, just copy it to `.env`:
```bash
cp .env.example .env
```

The only part that requires manual configuration is the `NEXT_PUBLIC_AUTH_CLIENT_SECRET`. This will be configured later after Keycloak (an authorisation server) is configured

NOTE: Keycloak uses PostreSQL, but this is different from the other PostreSQL container (which is used for storing Flipster specific data), so the credentials can, and should be different

---

# 4. Running containers
The database and Keycloak are run using [docker](https://www.docker.com/). These can be run with:
```bash
docker compose up [-d]
```

Where the `-d` is optional. If it is specified, the containers run in the background. If not specified, the command will block the terminal and the containers will go down once you stop the command.

NOTE: These will need to be running when performing any database actions or authentication

---

# 5. Database setup
By default, the database does not have any of the tables we require.

This can be set up using [sqlx-cli](https://lib.rs/crates/sqlx-cli). To install sqlx-cli, run
```bash
cargo install sqlx-cli
```

Then, we can navigate into the `api` directory (`cd api`), and run:
```bash
sqlx migrate run
```

---

# 6. Keycloak setup
[Keycloak](https://www.keycloak.org/) is used to authenticate our users. It requires some configuration through the UI before it can be used

1. Go to the keycloak web interface (`http://<ip>:8180/admin`)
2. Login with the credentials in `.env` and go to the administration console
3. Create a new realm called `flipster` (lower case) by clicking on `Master` in the top left
4. In `Realm Settings`, click on the `Login` tab, and choose desired settings (`User registration`, `Forgot password`, etc.)
5. In `Clients`, click `Create` and name the client the same as in `.env` (`react-auth` by default)
6. Turn on client authentication
7. Put `http://localhost:5173/*` in `Valid redirect URIs`
8. Put `http://localhost:5173` in `Web origins`
9. Go to `Credentials` and copy the client secret into `.env` where it says `<client_secret>`
10. To add Google login or similar, go to `Identity providers` and `Add provider`, then fill in the details

# 7. Running the front and back end
**Using make**
Make has several useful commands configured. The most useful one is `make run`, which will run the front end and the back end and update both when files are modified.

This requires [cargo watch](https://github.com/watchexec/cargo-watch), which will rerun a cargo command when a file change is detected. In this case, `make run` will use `cargo watch -x run`

If you have [tmux](https://github.com/tmux/tmux) and would like to use it, `make run-tmux` will start the front and back end in separate tmux sessions. `make stop-tmux` will kill these sessions

**Manually**
To run the front end, go to the `web` directory (`cd web`), and run:
```bash
yarn dev -p 5173
```

Where `-p` specifies the port number of the website

---

To run the back end, go to the 'api` directory (`cd api`), and run:
```bash
cargo run
```

If you would like it to automatically rebuild when you make file changes, see ***Using make*** for how to install cargo watch, then use the following command instead of above:
```bash
cargo watch -x run
```

---

# 8. View the website!
Go to http://localhost:5173 to view the website

