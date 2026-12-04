FROM python:3.15.2-alpine3.24
RUN apk upgrade --no-cache && pip3 install --no-cache-dir --upgrade pip slack_sdk

COPY lib/slack.py /slack/slack.py
ENTRYPOINT [ "python3", "/slack/slack.py" ]
