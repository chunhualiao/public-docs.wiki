INSTALL
* on MacOS: brew install gnu-sed, then set sed to use gnu-sed, otherwise error later on
* vi docker-compose.env , add two lines to enable recursive search of things within the consumer folder

```
PAPERLESS_TIME_ZONE=America/Los_Angeles
PAPERLESS_OCR_LANGUAGE=eng
PAPERLESS_CONSUMER_RECURSIVE=true
PAPERLESS_CONSUMER_SUBDIRS_AS_TAGS=true
```

## stop and restart

```
docker compose down
# Move your documents into the consume directory
docker compose up -d
```