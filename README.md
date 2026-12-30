# Cuoral for Expo

Add Cuoral's live chat, ticket support and customer analytics to your Expo app. It works in Expo Go, so you can try it without a native build.

> Using bare React Native (React Native CLI)? Use [`cuoral-react-native`](https://www.npmjs.com/package/cuoral-react-native) instead.

- [Quick start](#quick-start)
- [Tell Cuoral who the customer is](#tell-cuoral-who-the-customer-is)
- [Show signed-in customers their tickets](#show-signed-in-customers-their-tickets)
- [Track what customers do](#track-what-customers-do)
- [Reference](#reference)
- [How the chat opens on each platform](#how-the-chat-opens-on-each-platform)
- [Troubleshooting](#troubleshooting)

## Before you start

- Expo SDK 54 or later, with React Native 0.81.5 or later and Node.js 20.19.4 or later
- iOS or Android. The SDK doesn't run in a web build.
- Your **public key**. In the Cuoral dashboard, open **Configurations → Widget Integration** and copy it.

## Quick start

**1. Install the package** and the Expo modules it uses:

```bash
npx expo install cuoral-react-native-expo expo-web-browser expo-secure-store react-native-svg
```

**2. Check your Babel settings.** If your `babel.config.js` has this plugin, remove it. It breaks network requests in Expo SDK 54:

```javascript
// Remove this
plugins: [
  ['@babel/plugin-transform-private-methods', { loose: true }],
],
```

**3. Add the chat button** to your app:

```jsx
import { CuoralLauncher } from 'cuoral-react-native-expo';

export default function App() {
  return (
    <>
      {/* Your app */}
      <CuoralLauncher publicKey="your-public-key" />
    </>
  );
}
```

**4. Run `npx expo start`** and open the app in Expo Go or a simulator. A chat button appears in the bottom-right corner. Tap it to open the chat.

## Tell Cuoral who the customer is

If the customer is signed in to your app, pass their details. The chat then skips asking for them, and your agents see who they're talking to.

```jsx
<CuoralLauncher
  publicKey="your-public-key"
  email={user.email}
  firstName={user.firstName}
  lastName={user.lastName}
/>
```

Pass the email and both names. If you also pass a signed-in user token (next section), the email and one name are enough.

## Show signed-in customers their tickets

Anyone can type an email into a chat, so Cuoral only shows a customer their **tickets** and their **past chats from other devices** when your server proves they're signed in. Your server does this by signing a short token.

### What your customers see

| | With a valid token | Without a token (or an expired one) |
| --- | --- | --- |
| Chat | ✅ | ✅ |
| Tickets tab | ✅ See and create their tickets | Hidden |
| Past chats | Chats made while signed in, from any device, plus chats from this device | Only chats from this device |
| Your agents see | **Verified** | **Email not verified** |

### 1. Create your identity secret

In the Cuoral dashboard, open **Developer → Identity verification** and create your secret. Keep it on your server only: never put it in your app.

> **Timing matters.** Until you create the secret, past chats still load by email alone, as they always have. Creating it switches to the rules above straight away, so release your app update first, then create the secret.

### 2. Sign a token on your server

The token holds the customer's email and an expiry time. One hour is a good default. It's a standard JWT signed with HS256, so any JWT library works. In Node.js:

```js
const jwt = require('jsonwebtoken');

const userToken = jwt.sign({ email: user.email }, process.env.CUORAL_IDENTITY_SECRET, {
  algorithm: 'HS256',
  expiresIn: '1h',
});
```

### 3. Pass the token to the app

Send the token to your app and pass it with the **same email**:

```jsx
<CuoralLauncher
  publicKey="your-public-key"
  email={user.email}
  firstName={user.firstName}
  userToken={userToken}
/>
```

### 4. Keep the token fresh

A token stops working when it expires. The chat keeps working, but the Tickets tab disappears until it gets a new one. Apps often stay open for hours, so get a fresh token from your server before the old one expires. The chat always opens with the latest `userToken` you pass.

```jsx
import { useEffect, useState } from 'react';
import { CuoralLauncher } from 'cuoral-react-native-expo';

function SupportButton({ user }) {
  const [userToken, setUserToken] = useState();

  useEffect(() => {
    // Your own call to your server, which signs the token
    const refresh = () => getCuoralTokenFromYourServer().then(setUserToken);
    refresh();
    const timer = setInterval(refresh, 50 * 60 * 1000); // for a 1-hour token
    return () => clearInterval(timer);
  }, []);

  return (
    <CuoralLauncher
      publicKey="your-public-key"
      email={user.email}
      firstName={user.firstName}
      userToken={userToken}
    />
  );
}
```

### When the customer signs out

Clear their Cuoral session, then stop passing `userToken` and their details:

```jsx
const cuoralRef = useRef(null);

// <CuoralLauncher ref={cuoralRef} ... />

const handleSignOut = async () => {
  await cuoralRef.current?.clearSession();
  await signOutOfYourApp();
};
```

## Track what customers do

Give `CuoralLauncher` a ref, then use it to send screens, errors and your own events. They show up in the customer's timeline in Cuoral, if Customer Intelligence is turned on for your organization.

```jsx
import { useEffect, useRef } from 'react';
import { CuoralLauncher } from 'cuoral-react-native-expo';

export default function App() {
  const cuoralRef = useRef(null);

  useEffect(() => {
    cuoralRef.current?.trackPageView('/home', { screen_name: 'HomeScreen' });
  }, []);

  return <CuoralLauncher ref={cuoralRef} publicKey="your-public-key" />;
}
```

**Screens:**

```jsx
cuoralRef.current?.trackPageView('/checkout', { cart_items: 3 });
```

**Errors:**

```jsx
try {
  await processPayment();
} catch (error) {
  cuoralRef.current?.trackError(error.message, error.stack, { amount: 99.99 });
}
```

**Your own events**, with a name, a category and any details:

```jsx
cuoralRef.current?.trackCustomEvent('add_to_cart', 'ecommerce', {
  item_id: '12345',
  price: 29.99,
  quantity: 2,
});
```

Suggested categories: `ecommerce`, `navigation`, `engagement`, `conversion`, `user_action`, `error`, `preferences` and `media`.

Screens and errors are sent straight away. Your own events are sent in groups, every 2 seconds or once 10 are waiting. Call `cuoralRef.current?.flush()` to send them now. Never put passwords or card numbers in event details.

## Reference

**`CuoralLauncher` props**

| Prop | Default | What it does |
| --- | --- | --- |
| `publicKey` | **Required** | Your public key. |
| `email`, `firstName`, `lastName` | none | The customer's details. |
| `userToken` | none | A signed-in user token from your server. |
| `buttonColor` | `'#007AFF'` | The button's color. Also colors the chat's toolbar. |
| `buttonPosition` | `'bottomRight'` | `'bottomRight'`, `'bottomLeft'`, `'topRight'` or `'topLeft'`. |
| `buttonSize` | `60` | The button's size, in points. |
| `buttonIcon` | Message icon | Text or an emoji to show instead. |
| `showFloatingButton` | `true` | Set to `false` to hide the button. Open the chat with `open()` instead. |
| `debug` | `false` | Set to `true` to log what the SDK does. Leave it off in production. |
| `widgetBaseUrl` | Cuoral's chat page | Only change this if Cuoral asks you to. |

**Methods** (on the ref)

| Method | What it does |
| --- | --- |
| `open()` | Opens the chat. |
| `close()` | Closes the chat. |
| `clearSession()` | Ends the customer's Cuoral session and clears its data. Call it when they sign out. |
| `getSessionId()` | Returns the current session ID. |
| `trackPageView(screen, details?)` | Records a screen view. |
| `trackError(message, stack?, details?)` | Records an error. |
| `trackCustomEvent(name, category, details?)` | Records one of your own events. |
| `flush()` | Sends any events still waiting. |

The SDK keeps the customer's session between app launches, stored securely with `expo-secure-store`, and checks it with Cuoral when the app starts.

## How the chat opens on each platform

The chat opens in an in-app browser that slides up from the bottom.

- **iOS** uses Safari View Controller. Apple requires it to show the address bar and a **Done** button.
- **Android** uses Chrome Custom Tabs, and hides the address bar when it can.

## Troubleshooting

**"Cannot assign to read-only property 'NONE'"**
Remove `@babel/plugin-transform-private-methods` with `loose: true` from `babel.config.js` (see [Quick start](#quick-start)), then clear the caches:

```bash
rm -rf node_modules/.cache .expo
npx expo start --clear
```

**The chat doesn't open**
Check your public key, then set `debug={true}` and look at the logs.

**The session isn't kept between launches**
Check that `expo-secure-store` is installed (`npx expo install expo-secure-store`). It works on iOS and Android, not on web.

**Your events don't show in Cuoral**
Check that Customer Intelligence is turned on for your organization. Your own events are sent every 2 seconds, so wait a moment, or call `flush()`.

**The Tickets tab doesn't show for a signed-in customer**
- Check that you've created your identity secret in **Developer → Identity verification**.
- Check that the token's email matches the `email` you pass, apart from upper and lower case.
- Check that the token hasn't expired. See [Keep the token fresh](#4-keep-the-token-fresh).
- Check that the token was signed with your current secret. Rotating the secret makes older tokens stop working.
- Check that you pass the customer's email and at least one name.

## Support

- Documentation: https://docs.cuoral.com
- Email: support@cuoral.com

## License

MIT
