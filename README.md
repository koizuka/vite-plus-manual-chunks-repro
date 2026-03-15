# vite-plus-manual-chunks-repro

Minimal reproduction for [voidzero-dev/vite-plus#900](https://github.com/voidzero-dev/vite-plus/issues/900).

## Issue

After `vp migrate`, projects using object-form `manualChunks` in `vite.config.js` fail to build because Rolldown only supports the function form.

## Steps to reproduce

```bash
# 1. Install dependencies (pre-migration state)
git checkout pre-migration
npm install
npm run build  # ✅ succeeds with Vite + Rollup

# 2. Migrate to Vite+
vp migrate

# 3. Build with Vite+
vp build  # ❌ fails: TypeError: manualChunks is not a function
```

Or use the already-migrated `main` branch:

```bash
git checkout main
npm install
vp build  # ❌ fails
```

## Expected behavior

`vp migrate` should convert object-form `manualChunks` to function form, or at minimum warn about the incompatibility.
