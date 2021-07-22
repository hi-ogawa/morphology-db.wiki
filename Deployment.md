Deploy backend to Google Cloud Run

```bash
# Download script
wget -O run.sh https://raw.githubusercontent.com/hi-ogawa/cloud-run-script/master/run.sh

# Setup Google Cloud project
bash run.sh setup-project
bash run.sh setup-run

# Build image
docker-compose build backend

# Deploy
bash run.sh deploy
bash run.sh show url => https://backend-3fxx36xsda-an.a.run.app
```


References

- https://github.com/hi-ogawa/cloud-run-script
