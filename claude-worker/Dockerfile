# Claude worker: Python, Anthropic's own Python library (pinned), and the
# worker script. Python 3.12 on Debian 13 (trixie), like the dashboard: a Build gets
# Debian security fixes, never a new Python or Debian release by surprise.
FROM python:3.12-slim-trixie

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

COPY requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir -r /tmp/requirements.txt

WORKDIR /worker
COPY worker.py /worker/worker.py

CMD ["python", "/worker/worker.py"]
