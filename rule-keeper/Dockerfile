FROM python:3.15.2-alpine3.24@sha256:0f9552bb28711333da16915ec146f5e6bb44a7fdac9ced15dc17c2e0206346dd

WORKDIR /usr/src/app
RUN apk update && apk add git

RUN adduser -D rulekeeper
USER rulekeeper

COPY requirements.txt .
RUN ls
RUN pip install --no-cache-dir -r requirements.txt
RUN git config --global --add safe.directory /usr/src/app

CMD [ "python", "./rule-keeper/main.py" ]
