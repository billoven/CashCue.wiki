```mermaid
flowchart TB
    subgraph Server[Ubuntu Server]
        direction TB

        subgraph System[System Setup]
            GROUP[Create system group 'cashcue']
            LOG_DIR[Create & secure log directory<br>/var/log/cashcue]
            CONFIG_DIR[Create & secure config directory<br>/etc/cashcue]
        end

        subgraph Backend[Python Backend]
            VENV[/opt/cashcue/venv/]
            APP_CODE[Copy Python code<br>app/, lib/, adm/]
            REQUIREMENTS[Install requirements.txt]
        end

        subgraph Frontend[PHP Web Frontend]
            WEB[/var/www/html/cashcue/]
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
            CONF[/etc/cashcue/cashcue.conf/]
            TEMPLATE[Install default template<br>cashcue.conf.template]
        end

        subgraph Logs[Logs]
            LOGS[/var/log/cashcue/<br>realtime_price.log<br>daily_price.log<br>snapshot.log/]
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
