These are instructions for installing PostgreSQL on your computer as part of the [Database Setup step](https://github.com/dondi/GRNsight/wiki/Initial-Setup#3-database-setup) of the [Initial Setup](https://github.com/dondi/GRNsight/wiki/Initial-Setup) for GRNsight.

## macOS Users (Recommended: Homebrew)

1. **Install PostgreSQL**

- Make sure Homebrew is installed. If not, install it from https://brew.sh
- Install PostgreSQL via Homebrew

    ```
    brew install postgresql@<version>
    ```

- Replace <version> with the PostgreSQL version you installed (e.g., 17)

- Add PostgreSQL to your PATH (so `psql` and `postgres` commands are available):

    ```
    echo 'export PATH="/opt/homebrew/opt/postgresql@<version>/bin:$PATH"' >> ~/.zshrc
    source ~/.zshrc
    ```

2. **Initialize the Database Cluster**

- If your terminal emits a message that looks like `initdb --locale=C -E UTF-8 location-of-cluster`, then your installer has initialized a database for you. `location-of-cluster` here is the folder where PostgreSQL stores all database data
- Homebrew automatically creates a default cluster (your `location-of-cluster`):

    ```
    /opt/homebrew/var/postgresql@<version>
    ```

    <img width="436" height="55" alt="image" src="https://github.com/user-attachments/assets/224dc931-1a0c-4858-a242-013ba197fbd8" />

3. **Start and Stop the Server**

- Start PostgreSQL as a background service (You can save this command for later use):

    ```
    brew services start postgresql@<version>
    ```

- Stop PostgreSQL (You can save this command for later use):

    ```
    brew services stop postgresql@<version>
    ```

- Or, to run manually in a terminal without a background service:

    ```
    LC_ALL="en_US.UTF-8" /opt/homebrew/opt/postgresql@<version>/bin/postgres -D /opt/homebrew/var/postgresql@<version>
    ```

4. **Verify Installation**

    ```
    psql --version      # should show psql (PostgreSQL) <version>
    psql postgres       # connect to default database
    SELECT version();   # confirm server version is <version>
    ```

    If you start the PostgreSQL with Homebrew, the first line you can see is psql (<version> (Homebrew))

    <img width="310" height="49" alt="image-1" src="https://github.com/user-attachments/assets/cfa7386e-46db-4bde-9a4e-3c16af1fbcb6" />


5. **Troubleshooting**

    **PostgreSQL fails to start after Homebrew installation (macOS)**

    After installing PostgreSQL with Homebrew on macOS, you may encounter a situation where:

    - Starting the server fails with an error
    - Stopping the server reports that no server is running

    This usually means PostgreSQL is already running in the background and the port is in use.

    **Fix**:
    1. Check if PostgreSQL is already running

        Open Activity Monitor and search for `postgres`.

    - If you see active `postgres` processes, the server is already running and occupying a port.

    2. Identify the port PostgreSQL is using

        1. Navigate to your Homebrew PostgreSQL data directory (this is the same `location-of-cluster` created during **Initialize the Database Cluster**).
        2. Open the file `postgresql.conf`.
        3. Search for the line:

            ```
            port =
            ```

        - The default port is `5432`, but note the actual value in case it is different.

    3. Check which process is using the port

        Replace <port> with the port number you found (for example, 5432):

        ```
        sudo lsof -nP -iTCP:<port> -sTCP:LISTEN
        ```

        If PostgreSQL is running, this command will return the **PID** of the process using the port.

    4. Terminate the conflicting process (if needed)

        If the port is being held by an unwanted or stale PostgreSQL process, terminate it using:

        ```
        sudo kill -TERM <PID>
        ```

        After killing the process, try starting again.

6. After installing your local database, you will want to either add a password to your default user postgres, or create a new user or superuser with a password if this was not done during the installation process. This is necessary so that GRNsight can use these credentials to log in to your database to perform database calls.
    * [OPTION 1]: Adding a password to default user postgres

        1. To edit the default user postgres, in Terminal type the following (replacing <new-password> with your chosen password).

                    sudo -u postgres psql -c "ALTER USER postgres PASSWORD '<new-password>';"

     * [OPTION 2]: Creating a new user with a password

        1. To add a new user, in Terminal type the following (replacing <username> with your chosen username and <new-password> with your chosen password).

                    sudo -u postgres psql -c "CREATE ROLE <username> SUPERUSER LOGIN PASSWORD '<new-password>';"
        - > On MacOs if you receive the error in your terminal `psql: FATAL:  role "postgres" does not exist`, then try this solution from Stack Overflow(https://stackoverflow.com/questions/15301826/psql-fatal-role-postgres-does-not-exist?page=2&tab=scoredesc#tab-top):
          - `sudo -u postgres createuser -s postgres`

## Windows Users

1. **Install**

- Download PostgreSQL from https://www.postgresql.org/download/windows/
- Follow the installer instructions and **save the password** when prompted — this is the password for the default `postgres` user.


2. **Ensure that you can invoke Postgres commands on the command line**

- Depending on the installer, this may have already been done for you:
- If not, search "Edit the system environment variables" from the Windows taskbar. From there open Environment Variables and edit the Path variable.
    - Within this variable use New to add `C:\Program Files\PostgreSQL\{postgres_version}\bin` and `C:\Program Files\PostgreSQL\{postgres_version}\lib`


3. **Initialize the Database**

- The installer will typically initialize a default cluster automatically.
- If not, open a terminal (Command Prompt or PowerShell) and run:

    ```
    initdb --locale=C -E UTF-8 "C:\path\to\cluster"
    ```

- Replace `"C:\path\to\cluster"` with your desired folder for the database (you don't need to create a folder, the command will create the folder for you, just create the name).


4. **Start and Stop the Server**

- Start PostgreSQL via terminal:

    ```
    pg_ctl start -D "C:\path\to\cluster"
    ```

- Stop PostgreSQL via terminal:

    ```
    pg_ctl stop -D "C:\path\to\cluster"
    ```
- _Note that if you have your computer configured to start the database server automatically, you will not need to manually start/stop the database._

5. **Verify Installation**

- Open terminal and run

    ```
    psql -U postgres
    SELECT version();
    ```

## Linux Users

- The MacOS and Windows instructions will _probably_ not work for you. You can try at your own risk to check.
- Linux users can try these [instructions](https://www.geeksforgeeks.org/install-postgresql-on-linux/) and that should work for you (...maybe...). If it doesn't try googling instructions with your specific operating system. Sorry!
