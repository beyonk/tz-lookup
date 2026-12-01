tz-lookup
=========
This library allows you to look up the time zone of a location given its latitude and longitude.
It works in both the browser and in Node.JS, and is very fast and lightweight (~71KB).

It is a fork of a library used in production for [The Dark Sky API][1]. As the library is no longer maintained under an
Open Source License, it has been forked to allow us to continue using it.

[1]: https://darksky.net/dev/

Usage
-----
To install:

    npm install @beyonk/tz-lookup

Node.JS usage:

```javascript
var tzlookup = require("@beyonk/tz-lookup");
console.log(tzlookup(42.7235, -73.6931)); // prints "America/New_York"
```

Browser usage:

```html
<script src="tz.js"></script>
<script>
alert(tzlookup(42.7235, -73.6931)); // alerts "America/New_York"
</script>
```

**Please take note of the following:**

*   The exported function call will throw an error if the latitude or longitude
    provided are NaN or out of bounds. Otherwise, it will never throw an error
    and will always return an IANA timezone database string. (Barring bugs.)

*   The timezones returned by this module are approximate: since the timezone
    database is so large, lossy compression is necessary for a small footprint
    and fast lookups. Expect errors near timezone borders far away from
    populated areas. However, for most use-cases, this module's accuracy should
    be adequate.
    
    If you find a real-world case where this module's accuracy is inadequate,
    please open an issue (or, better yet, submit a pull request with a failing
    test) and I'll see what I can do to increase the accuracy for you.

GitHub Packages access
----------------------

Private `@beyonk/*` packages are hosted on GitHub Packages. To install this repo's dependencies, authenticate once per machine with the GitHub CLI:

```sh
gh auth refresh -h github.com -s read:packages
npm config set //npm.pkg.github.com/:_authToken "$(gh auth token)"
```

This saves the token in your user `~/.npmrc`, which pnpm also reads. Never add it to this repo's `.npmrc`. If `gh` says you aren't logged in, run `gh auth login` first. If installs later fail with a 401, run the second command again.

Sources
-------
Timezone data is sourced from Evan Siroky's [timezone-boundary-builder][tbb].
The database was last updated on 6 Jan 2019.

To regenerate the library's database yourself, you will need to install GDAL:

```
$ brew install gdal # on Mac OS X
$ sudo apt install gdal-bin # on Ubuntu
```

Then, simply execute `rebuild.sh`. Expect it to take 10-30 minutes, depending
on your network connection and CPU.

[tbb]: https://github.com/evansiroky/timezone-boundary-builder/
