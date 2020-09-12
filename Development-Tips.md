## Auto-merging `yarn.lock` merge conflicts

**Solution**: [npm-merge-driver](https://www.npmjs.com/package/npm-merge-driver)

1. `cd` into your repo
2. Run the following:
```bash
npx npm-merge-driver install \
    --driver-name yarn-merge-driver \
    --driver "npx npm-merge-driver merge %A %O %B %P -c yarn" \
    --files yarn.lock
```

That's all. The merge driver will automagically fix merge conflicts for the lock file.

**Note**: You only need to run this once per place you have the repo cloned.