Detected: a Node.js app (Express), deployable.
Data: this project writes a SQLite file (data/app.db). Files an app writes to its own disk are lost on every deploy and restart, so it needs a volume to keep them.
Suggested volume: 1 GiB mounted at /app/data
Estimated monthly cost: instance 7.00 CAD + volume 0.25 CAD = 7.25 CAD
Next: confirm the volume and its price with the user, then call deploy_source with volume.
