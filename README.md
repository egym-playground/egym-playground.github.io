# egym-playground.github.io

Static stand-in for egym-link, used for an NFC scan-to-track demo on a local BMA (Galaxy) debug build.

- `.well-known/apple-app-site-association`: lets the TestBrandXt and TheLab apps (team K5927YQGRR) open links on this domain.
- `api/client/v1/deep-link-info`: the response the app fetches for any link on this host; opens the Workouts MWA.

Tag URL: `https://egym-playground.github.io/testbrandxt-scan?tagId=EOS-000089`

Not for production use.
