```mermaid
flowchart TB
    subgraph Server[Ubuntu Server]
        direction TB

        subgraph System[System Setup]
            GROUP[Create system group 'cashcue']
            LOG_DIR[Create & secure log directory<br>\/var/log/cashcue]
            CONFIG_DIR[Create & secure config directory<br>\/etc/cashcue]
        end

        subgraph Backend[Python Backend]
            VENV[\/opt/cashcue/venv/]
            APP_CODE[Copy Python code<br>app/, lib/, adm/]
            REQUIREMENTS[Install requirements.txt]
        end

        subgraph Frontend[PHP Web Frontend]
            WEB[\/var/www/html/cashcue/]
            WEB_CODE[Copy PHP/Bootstrap files<br>web/]
        end

        subgraph Database[MySQL Database]
            SCHEMA[Create database & tables<br>from schema.sql]
            USERS[Create DB user with R/W access<br>according to cashcue.conf]
        end

        subgraph Cron[Cron Jobs]
            CRON_RT[Update realtime prices<br>every 5 min]
            CRON_DAILY[Update daily prices<br>every day at 18:00]
            CRON_SNAPSHOT[Update portfolio snapshot<br>every day at 18:05]
        end

        subgraph Config[Configuration]
            CONF[\/etc/cashcue/cashcue.conf/]
            TEMPLATE[Install default template<br>cashcue.conf.template]
        end

        subgraph Logs[Logs]
            LOGS[\/var/log/cashcue/<br>realtime_price.log<br>daily_price.log<br>snapshot.log/]
        end
    end

    %% Connections
    GROUP --> LOG_DIR
    GROUP --> CONFIG_DIR
    CONFIG_DIR --> CONF
    TEMPLATE --> CONF

    VENV --> REQUIREMENTS
    APP_CODE --> VENV
    CONF --> VENV
    CONF --> APP_CODE

    WEB_CODE --> WEB
    CONF --> WEB

    SCHEMA --> Database
    USERS --> Database

    VENV --> CRON_RT
    VENV --> CRON_DAILY
    VENV --> CRON_SNAPSHOT
    CRON_RT --> Database
    CRON_DAILY --> Database
    CRON_SNAPSHOT --> Database

    Database --> LOGS
    CONF --> CRON_RT
    CONF --> CRON_DAILY
    CONF --> CRON_SNAPSHOT
```


# 1. Prerequisite

Install required system packages:

<pre> 
sudo apt update
sudo apt install -y python3 python3-venv python3-pip mysql-client mysql-server \
                    git curl wget rsync unzip cron
</pre>


Ensure MySQL root user can access locally (used by install_cashcue_db.sh).

# 2. Clone the CashCue repository
<pre>
cd /opt
sudo git clone https://github.com/billoven/CashCue.git cashcue
cd cashcue
</pre>

# 3. Set up system group

The Makefile automatically ensures the cashcue system group exists:

<pre>sudo make system-group</pre>

This group will be used for:

* /etc/cashcue/cashcue.conf ownership
* /var/log/cashcue ownership

# 4. Install Python environment and backend
<pre>
sudo make venv
sudo make install
</pre>

* Creates a virtual environment in /opt/cashcue/venv
* Installs Python dependencies from requirements.txt
* Copies Python code (app, lib, adm) into /opt/cashcue

# 5. Install PHP/Bootstrap web frontend
<pre>sudo make install-web</pre>


* Copies web files from web/ to /var/www/html/cashcue
* Excludes logs, temporary files, and Python caches

# 6. Install default configuration
<pre>sudo make install-config</pre>

Installs /etc/cashcue/cashcue.conf from conf/cashcue.conf.template if it doesn’t exist
Warning: You must edit /etc/cashcue/cashcue.conf to set production DB credentials and other parameters

Secure the configuration:

<pre>sudo make secure-config</pre>

* Sets ownership: root:cashcue
* Sets permissions: 640

# 7. Secure log directory
<pre>sudo make secure-logs</pre>


* Creates /var/log/cashcue if missing
* Sets ownership: root:cashcue
* Sets permissions: 750

# 8. Initialize the database
<pre>sudo make init-db</pre>

* Executes adm/install_cashcue_db.sh
* Creates database cashcue if missing
* Creates user defined in /etc/cashcue/cashcue.conf
* Grants read/write access to local network hosts (e.g., 192.168.17.*)

# 9. Set up cron jobs
<pre>sudo make cron</pre>

Installed cron jobs:
* Realtime prices every 5 minutes start at 9:00 ends at 17:30 
* Daily prices at 18:00
* Portfolio snapshot at 18:05

# 10. Write deployed version
<pre>sudo make write-version</pre>

Saves current Git tag/commit to /opt/cashcue/VERSION

# 11. Full deployment (all steps in order)
<pre>sudo make deploy</pre>

This target runs:

* pre-install → show installed version
* system-group → create cashcue group
* install → Python backend
* install-web → PHP frontend
* init-db → create DB & tables
* secure-config → fix permissions of config
* secure-logs → fix permissions of logs
* write-version → record Git version
* cron → setup cron jobs

✅ After this step, the CashCue system is fully installed and operational.

# 12. Upgrading CashCue
<pre>sudo make upgrade</pre>


* Pulls latest changes from GitHub
* Reinstalls Python and PHP files
* Updates version and cron

# 13. Uninstalling CashCue
<pre>sudo make uninstall</pre>

* Removes Python backend, PHP frontend, cron jobs

⚠️ WARNING: This deletes all installed files — database is not deleted.

# 14. Notes

* Config template: conf/cashcue.conf.template
* Logs: /var/log/cashcue
* Python environment: /opt/cashcue/venv
* Web frontend: /var/www/html/cashcue
* System group: cashcue

This guide assumes:

* Ubuntu server (tested 22.04/24.04)
* MySQL/MariaDB installed
* Python 3.11+

All manual steps are replaced by Makefile automation; after make deploy the system is ready to run.