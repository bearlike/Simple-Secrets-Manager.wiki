**Clone repository**

```bash
git clone --depth 1 https://github.com/bearlike/simple-secrets-manager
cd simple-secrets-manager
```

### Build and Deploy using Docker (Recommended) 🐳

Run the following command to build and deploy the application using Docker Compose:
```bash
docker pull ghcr.io/bearlike/simple-secrets-manager:latest
docker compose up -d
```

### Manual Installation

#### Setup Steps

1. Create a `.env` file in the project root to configure MongoDB connection.

   ```sh
   CONNECTION_STRING=mongodb://username:password@mongo.hostname:27017
   ```

2. **Install dependencies**

   ```bash
   pip3 install -r requirements.txt
   # Or if using Poetry
   poetry install
   ```

3. **Start the server**

   ```bash
   python3 server.py
   ```

4. **Access the application**: Browse to `http://server_hostname:5000/api` to access the Swagger UI

For user creation and initial setup, see the [First-Time Usage Guide](https://github.com/bearlike/simple-secrets-manager/wiki/First%E2%80%90Time-Usage).
