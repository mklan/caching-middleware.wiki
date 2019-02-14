v1:

One small step for 
```diff
- const { createCache, createCacheMiddleware } = require('caching-middleware');
+ const createCacheMiddleware = require('caching-middleware');

 const cacheMiddleware = createCacheMiddleware({
-      keyPath: ['tokenContent', 'userId'],
       // context for more flexibility
+      context: req => ({ userId: req.tokenContent.userId }),
-      primary: userId => cache.getObj(userId),
+      primary: ctx => cache.getObj(ctx.userId),
-      fallback: userId => User.findOneById(userId),
+      fallback: ctx => User.findOneById(ctx.userId),
-      update: (userId, user) => cache.setObj(userId, user),
+      update: ({ user }, ctx) => cache.setObj(ctx.userId, user),
+      resultKey: 'cacheResult', // result key is now variable
  });
```
