# 2D Space Shooter: Netcode for GameObjects on Edgegap

![Add Edgegap dedicated game servers to Unity's 2D Space Shooter sample built with Netcode for GameObjects.](docs/images/card.jpg)

This sample shows a headless Linux server on Edgegap for a Unity project using [Netcode for GameObjects](https://github.com/Unity-Technologies/com.unity.netcode.gameobjects) (NGO) as its networking solution.

It uses the open-source 2D sample project `2DSpaceShooter` from [Unity bitesize samples](https://github.com/Unity-Technologies/com.unity.multiplayer.samples.bitesize/). The project targets `Unity 2021.3 LTS` (opened with 2021.3.45f2) with the Linux Dedicated Server Build Support module.

For a current NGO walkthrough with matchmaking, see the [Unity NGO guide](https://docs.edgegap.com/docs/sample-projects/unity-netcodes/unity-netcode-on-edgegap) (Boss Room sample).

## Build the server

1. Open the project in Unity 2021.3 LTS.
2. Open **File > Build Settings**, select **Linux**, set **Server Build** (Dedicated Server), keep `Assets/Scenes/network` in the scene list and build to a `server` folder, for example `Builds/server/Server.x86_64`.
3. The server starts itself (`NetworkManager.StartServer()` on a Server build), listens on `0.0.0.0:7777` (UDP) and quits when the last client leaves, so the Edgegap deployment ends with the match.

## Containerize

Create a `Dockerfile` next to the `server` folder:

```dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates libglib2.0-0 && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY server/ /app/
RUN chmod +x /app/Server.x86_64
EXPOSE 7777/udp
ENTRYPOINT ["/app/Server.x86_64", "-batchmode", "-nographics", "-logFile", "-"]
```

```bash
docker build --platform linux/amd64 -t spaceshooter-server:local .
```

## Set up with the API

One script does the Edgegap side through the [Edgegap API](https://docs.edgegap.com/), no dashboard needed: it creates your registry, logs in with short-lived credentials, pushes the image, deletes the credentials, then creates the application and a version with one port named `netcode` (`7777`, `UDP`) and **Restart policy: never**. The version name is a UTC timestamp such as `20261217-1530`.

```powershell
$env:EDGEGAP_API_TOKEN = "token <your API token>"     # dashboard: User Settings > Tokens
./scripts/edgegap-setup.ps1 -Image spaceshooter-server:local
```

On macOS or Linux (needs `curl` and `jq`): `./scripts/edgegap-setup.sh --image spaceshooter-server:local`. The script is idempotent and prints the application name and version to use below. It only reads the token from the environment and writes nothing to tracked files.

<details><summary>The same calls with curl</summary>

```bash
A="authorization: $EDGEGAP_API_TOKEN"
# 1. registry (idempotent) and short-lived credentials
curl -s -X POST https://api.edgegap.com/v3/container-registry -H "$A"
curl -s -X POST https://api.edgegap.com/v3/container-registry/short-lived-credentials -H "$A" -H 'content-type: application/json' -d '{"label":"spaceshooter"}'
# -> docker login registry.edgegap.com --username <username> --password-stdin   (password = "secret")
docker tag spaceshooter-server:local registry.edgegap.com/<project>/ngo-2d-spaceshooter:20261217-1530
docker push registry.edgegap.com/<project>/ngo-2d-spaceshooter:20261217-1530
curl -s -X DELETE https://api.edgegap.com/v3/container-registry/short-lived-credentials/<id> -H "$A"
# 2. application and version
curl -s -X POST https://api.edgegap.com/v1/app -H "$A" -H 'content-type: application/json' -d '{"name":"ngo-2d-spaceshooter","is_active":true,"image":"<base64 icon>"}'
curl -s -X POST https://api.edgegap.com/v1/app/ngo-2d-spaceshooter/version -H "$A" -H 'content-type: application/json' -d '{"name":"20261217-1530","is_active":true,"docker_repository":"registry.edgegap.com","docker_image":"<project>/ngo-2d-spaceshooter","docker_tag":"20261217-1530","req_cpu":1024,"req_memory":2048,"req_video":0,"max_duration":60,"restart_policy":"never","ports":[{"port":7777,"protocol":"UDP","to_check":true,"tls_upgrade":false,"name":"netcode"}]}'
```

</details>

Prefer clicking? The [Edgegap dashboard](https://app.edgegap.com) offers the same steps.

## Deploy and play

Put the application name, the version name and an API token in the `EdgegapSampleHUD` component of the `network` scene (`appToken`, `appName`, `appVersionName`). The token is stored in the client build, so use it for local testing only. Build a Windows or Linux client and use **Create room & connect** to deploy a server and join it, or **Create room** and **Connect** from the list. In a real game the deployment call belongs on your backend.

More on Edgegap with Unity: [docs.edgegap.com](https://docs.edgegap.com).
