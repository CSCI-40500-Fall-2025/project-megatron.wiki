# Project's Logging Strategy
* Our logging is written to the console and recorded in `logs/server.log` on our server directory, and is set up in our `main.py` as `setup_logging()`
* **Log levels**: 
  * `DEBUG` –  message processing, token generation
  * `INFO` – successful translations, user interactions
  * `WARNING` – recoverable issues or fallback behavior
  * `ERROR` – failures such as API request failures or internal exceptions
  * `CRITICAL` – missing or invalid credentials, unrecoverable errors
* For CI, logging is set to `DEBUG` for full visibility, and logs are only written to the console
* For production, logging level is set to INFO, and logs are streamed to Sumo Logic, optionally written to rotating log files

# Logging Framework
* We chose Python's `logging` framework with custom handler (`SumoLogicHandler`) for the logging console
* `setup_logging()` configures:
  * Console handler - always enabled for real-time output
  * Rotating file handler - writes to `logs/server.log` in production (max size 5 MB, 5 backups)
  * Sumo Logic handler - posts logs in JSON format via HTTP POST to `SUMO_ENDPOINT`

# Logging Console
* We chose `Sumo Logic` for real-time log ingestion
* FastAPI logs are written to console and optionally to `logs/server.log`
* `SumoLogicHandler` posts logs to the configured `SUMO_ENDPOINT`
* Logs appear in the Sumo Logic dashboard for monitoring
* During CI runs, logs are only written to the console, and no logs are streamed to Sumo Logic

## Recent CI Run Reflecting Lowest Granularity Level
https://github.com/CSCI-40500-Fall-2025/project-megatron/actions/runs/19525519292/job/55897538628

## Logging Statements
* `INFO`: https://github.com/CSCI-40500-Fall-2025/project-megatron/blob/30feb777ae816707e3beaee2525e536829f04ab8/server/main.py#L111
* `CRITICAL`: https://github.com/CSCI-40500-Fall-2025/project-megatron/blob/30feb777ae816707e3beaee2525e536829f04ab8/server/main.py#L114
* `ERROR`: https://github.com/CSCI-40500-Fall-2025/project-megatron/blob/30feb777ae816707e3beaee2525e536829f04ab8/server/main.py#L123
* `WARNING`: https://github.com/CSCI-40500-Fall-2025/project-megatron/blob/30feb777ae816707e3beaee2525e536829f04ab8/server/main.py#L140

## Link to logging console
https://service.sumologic.com/ui/#/search/cc1cae07_c2d0_61b7_b948_0db64e41f461

