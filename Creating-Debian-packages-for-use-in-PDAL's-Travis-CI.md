We use [Travis CI](https://travis-ci.org/) for PDAL's [continuous integration builds](https://travis-ci.org/PDAL/PDAL). Travis builds PDAL both with and without many optional dependencies; many of these optional dependencies come from PDAL's [plugins](https://github.com/PDAL/PDAL/tree/master/plugins). Many of these optional dependencies are not widely used software projects, and therefore aren't available via the main Ubuntu package repositories or even third-party PPAs. Therefore, we have created [our own PPA](https://launchpad.net/~pdal/+archive/ubuntu/travis) to hold packages for use in Travis CI.

PDAL has enough optional third-party dependencies that it is impractical (or impossible, given Travis's build time limits) to build these dependencies from source on each continuous integration build.

This author is not an experienced Debian developer, so what follows should be taken with a large grain of salt. However, hopefully the rest of this document can give you a rough idea of how to go about creating a new Debian package for use in our PPA.

## Set up your system for Debian packaging

Travis CI runs [Ubuntu 12.04 LTS Server Edition 64 bit](http://docs.travis-ci.com/user/ci-environment/#CI-environment-OS), so things are easiest if you can get your hands on one of those. I used [Vagrant](https://www.vagrantup.com/) with the `hashicorp/precise64` box.

Both [Debian](https://wiki.debian.org/IntroDebianPackaging) (upon which Ubuntu is based) and [Ubuntu](http://packaging.ubuntu.com/html/) have packaging guides, and I used those to get set up. I also installed `git-buildpackage`, since I prefer to [package with git](https://wiki.debian.org/PackagingWithGit) instead of Ubuntu's favorite, bzr.

You'll also want to install `pbuilder`, or its git variant [git-pbuilder](https://wiki.debian.org/git-pbuilder) so you can test your packaging on a clean system.

## Clone the source repo and create the pristine tarball

I assume here that you're packaging up code contained in a git repository that uses cmake. Your mileage may vary if that's not your situation.

Clone your source repository onto your Ubuntu box:

```bash
git clone https://github.com/hobu/hexer
```

Before you start with packaging, you want to make sure that you can build on your system by hand. Do whatever you need to do to build your code — install libraries, etc etc.

Once things build out by hand, create a pristine tarball of your source. This tarball will eventually be uploaded to the Launchpad servers and you **can't change it, ever**, so make sure your source code is in a good state. To create the tarball, first find your package's version using `git-describe`:

```bash
git describe --tags
```

If your repository has tags, you'll see some sort of version string that represents the current state of your repository. If it doesn't have tags, you might have to make one yourself, or just arbitrarily use something (choose something low and rarely used, e.g. `0.0.1`). Now, with that version in mind, create your pristine tarball:

```bash
git archive --prefix hexer/ -o ~/tarballs/hexer_1.3.0.14.orig.tar.gz master
```

Notice the format of the tarball name. I use the fourth version digit to represent the number of commits since the last tag (as reported by `git-describe`) — if you're packaging an exact version, only use three version digits.

## Create the Debian packaging files

Now you need to create the Debian packaging files in the `debian/` subdirectory. There's helpers available that will create some of the files for you, but I usually make them by hand or copy them from another project; that's just personal preference. For an example of how I've set things up, see [my custom branch of hexer](https://github.com/gadomski/hexer/tree/debian).


## Test the build

Once the debian directory is set up the way you think it should be, test things out. If you are prompted to sign your build, you can if you'd like, or you can just cancel out — you won't be uploading these packages anywhere.

```bash
git-buildpackage
```

This will build your package with your default build settings. If things are broken or you see warnings that you don't like, fix things up and build again. Once everything's looking good, try it again using `pbuilder`, which builds out your project in a sandbox.

```bash
git-buildpackage --git-builder=/usr/bin/git-pbuilder
```

If you have problems, fix them up. Once you build successfully with pbuilder, build your package as source-only (launchpad only supports source-only packages).

```bash
git-buildpackage -S
```

Sign this package, as it will be the one you will upload. If the signing goes well, upload the package.

```bash
dput -f ppa:pdal/travis ../build-area/hexer_1.3.0.29-1_source.changes
```

Make sure you upload the `*_source.changes` file, not `*_amd64.changes` or any of the other files lying around. If this goes well, you'll get a quick confirmation email from launchpad that the package has been accepted, then in a while more notifications if the build failed on the launchpad server. If the build succeeds, you're good to go!

### Adding PPAs to your pbuilder

Sometimes you'll need non-standard package sources for your binary build, which means that you'll need to enable a PPA in your pbuilder. You can update your pbuilder base image by "logging in" and enabling the PPA.

```bash
git-pbuilder login --save-after-login
add-apt-repository ppa:boost-latest/ppa -y
apt-get update
exit
```