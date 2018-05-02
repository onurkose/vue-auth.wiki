Please take a look at the Guide pages of the original repo first.

Initial installation is the same as websanova/vue-auth

### First you need an Ajax library
```
import axios from 'axios';
import VueAxios from 'vue-axios';

Vue.use(VueAxios, axios);
Vue.axios.defaults.baseURL = 'https://your-laravel-passport-api.url/v1-or-whatever-else';
```

### Import the router
You should be using vue-router because it's the only router library supported by now:
```
import router from './router'
Vue.router = router
```
or
```
import router from './router'
new Vue({
 router
 ... store, render, providers etc.
})
```

### Authentication method is Bearer
**In short:**

Since Laravel Passport uses it, why not? But we need [a special driver](https://github.com/onurkose/vue-auth/blob/master/drivers/auth/laravel-passport-bearer.js) for it.

**Want more?**

JWT Auth implementation requires to handle access tokens to import from Header block of the response. But Laravel Passport supplies token_type, access_token, refresh_token and expires_in once you ask for a token. So we needed to have more functional driver to handle all of these tokens and informations.

### Installation of the plugin
Be careful about the auth key and the driver file name:
```
Vue.use(require('@websanova/vue-auth'), {
  auth: require('@websanova/vue-auth/drivers/auth/laravel-passport-bearer.js'),
  http: require('@websanova/vue-auth/drivers/http/axios.1.x.js'),
  router: require('@websanova/vue-auth/drivers/router/vue-router.2.x.js'),

  passportData: {
    client_id: Your Password Grant Client ID from the oauth_clients table (in numbers or string),
    client_secret: 'and the secret field of the same row (should be a string right?)'
  }
})
```

Please refer to [source code](https://github.com/onurkose/vue-auth/blob/master/src/auth.js), check the defaultOptions and find the keys that ends with **Data** (loginData, logoutData, fetchData etc.). You can overwrite all of those settings simply copy/modify/paste them into your installation block. For example:

```
Vue.use(require('@websanova/vue-auth'), {
  auth: require('@websanova/vue-auth/drivers/auth/laravel-passport-bearer.js'),
  http: require('@websanova/vue-auth/drivers/http/axios.1.x.js'),
  router: require('@websanova/vue-auth/drivers/router/vue-router.2.x.js'),

  loginData: {url: 'oauth-path/token'},

  passportData: {
    client_id: my_client_id,
    client_secret: 'my_client_secret'
  }
})
```

### Further modifications on the original code
* Original plugin uses refreshData function when:
  1. In a [beforeEach](https://router.vuejs.org/en/advanced/navigation-guards.html) navigation guard, each time you navigate somewhere,
  2. Initialization of the plugin once, but if it's set, it will do the work periodically.

  So I've changed it to work little bit less than that. In my version of plugin it does:
  1. Check the expireDate from local or session storage,
  2. If the token has expired or have one hour or less to expire, call the refresh_token request to Passport,
  3. Otherwise allow router/plugin to assume the session is sane and tokens are good.

* Original plugin uses only local storage (and cookies). But we have expires_in datum (thanks to Laravel Passport) so our tokens have a lifespan and we know how long. I've modified the storage usage, depending on the user preference of remember me check box. If user wants to be remembered, rememberMe cookie routes the prefered storage from sessionStorage to localStorage, so it never erases itself once the browser session ends. sessionStorage is default to store tokens which means by default, it'll clear once the browser is closed.