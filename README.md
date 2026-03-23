# DDP Graceful Shutdown

This project uses [`@meteorjs/ddp-graceful-shutdown`](https://github.com/meteor/ddp-graceful-shutdown) to handle SIGTERM signals gracefully, closing DDP connections gradually instead of killing them abruptly.

## How it was implemented

### 1. Install the package

```bash
meteor npm install @meteorjs/ddp-graceful-shutdown
```

### 2. Create `api/shutdown-handler.js`

```js
import { Meteor } from 'meteor/meteor';
import { DDPGracefulShutdown } from '@meteorjs/ddp-graceful-shutdown';

class SimpleDDPGracefulShutdown extends DDPGracefulShutdown {
  installSIGTERMHandler() {
    process.on(
      'SIGTERM',
      Meteor.bindEnvironment(() => {
        const gracePeriod =
          process.env.METEOR_SIGTERM_GRACE_PERIOD_SECONDS || 30;

        console.log(
          `Received SIGTERM. Shutting down in ${gracePeriod} seconds.`
        );

        this.closeConnections({ log: true });
      })
    );
  }
}

new SimpleDDPGracefulShutdown({
  gracePeriodMillis: 1000 * process.env.METEOR_SIGTERM_GRACE_PERIOD_SECONDS,
  server: Meteor.server,
}).installSIGTERMHandler();
```

### 3. Import in `api/main.js` (server entry point)

```js
import './shutdown-handler';
```



## What the client needs to do

1. Replace the placeholders in `settings.json` with your own values:
   - `MONGO_URL` — your MongoDB connection string
   - `ROOT_URL` — your app's public URL

2. Deploy normally:

```bash
meteor deploy <your-subdomain>.meteorapp.com --settings settings.json
```

When the container receives a SIGTERM (e.g. during a Galaxy deploy or scale-down), the server will log the shutdown message and close all DDP connections gracefully within the configured grace period.

## Testing on Galaxy

To manually trigger and observe the graceful shutdown:

1. Go to your app on [Galaxy](https://galaxy.meteor.com)
2. Open the **Containers** tab
3. Scale up to **2 or more containers**
4. Then scale back down. Galaxy will send a SIGTERM to the container being removed
5. Open the **Logs** tab

You should see the following message appear as the container shuts down:

```
Received SIGTERM. Shutting down in 30 seconds.
```

This confirms the SIGTERM handler is working and DDP connections are being closed gracefully.
