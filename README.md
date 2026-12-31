# Tapo Camera

View your Tapo cameras on an LG webOS TV.

This is an unofficial app. It is not made or endorsed by TP-Link or LG.

## Requirements

- An LG webOS TV with [Homebrew Channel](https://github.com/webosbrew/webos-homebrew-channel) (which normally means a rooted TV)
- A Tapo camera and Tapo account
- The TV and camera on the same network

Used on an LG OLED55C26LD (webOS 9.2.2) with a Tapo C530WS. Other models may behave differently.

## Install

1. On the TV, open **Homebrew Channel > Settings > Add repository**.
2. Enter `https://hibbsy81.github.io/tapo-tv/repo.json`
3. Install **Tapo Camera**.

## First use

1. In the Tapo phone app, turn on **Me > Third-Party Services > Third-Party Compatibility**.
2. Open Tapo Camera on the TV and sign in with your Tapo account.

If a camera rejects your account, create a **Camera Account** in the Tapo app (**Camera Settings > Advanced Settings**) and enter it when the TV app asks.

## Using the app

The app opens full screen on the last camera you watched.

| Button | In full screen |
|---|---|
| OK | Shows the controls |
| Left / Right or CH+ / CH− | Changes camera |
| 1–9 | Moves to a saved position (if you have saved any) |
| Back | Hides the controls, or goes back. With one camera, leaves the app |

Depending on the camera, the controls include sound, picture quality, movement, saved positions, privacy mode and spotlight.

Under **All Cameras > Me** you can set:

- **Back Returns To:** TV Default, Live TV or HDMI 1–4
- **Auto-Exit After:** 5, 10 or 30 minutes without a button press

## Troubleshooting

**Camera Not Found:** check the camera has power, is not on a guest Wi-Fi and shows as online in the Tapo app. Then choose **Search Again**.

**Sign-in fails:** check your email, password and Third-Party Compatibility. Wait before retrying, as repeated failures can lock the account or camera.

## Security and privacy

- Your password is sent to TP-Link to sign in. The TV stores hashed copies of it, sign-in tokens and any camera account password.
- Anyone with root access to the TV could read these.
- Camera connections are designed for a trusted home network. Camera certificates are not verified, and the camera account (RTSP) mode is unencrypted.
- Use a strong, unique Tapo password with two-step verification.
- Keep Telnet and SSH off on the TV when you are not using them.
- Never forward ports to your TV or camera.

## OLED screens

Don't leave a still picture on screen for long periods.

## Disclaimer and licence

Provided as is, without warranty. Do not rely on it as your only security monitoring. See [LICENSE](LICENSE).
