This page contains some issues I've met when building Aegisub on macos.

- [Installing the dependencies with homebrew](#installing-the-dependencies-with-homebrew)
  * [Issue with wxOSX](#issue-with-wxosx)
- [Additional build target on macOS](#additional-build-target-on-macos)
  * [Issue with freezing menubar](#issue-with-freezing-menubar)

# Installing the dependencies with homebrew

To install the dependencies with homebrew, run
```sh
brew install autoconf automake boost ffmpeg ffms2 fftw freetype fribidi gettext icu4c libass lua luarocks m4 pkg-config wxmac
brew install hunspell uchardet  # optional
```

Some packages are installed as keg-only. You need to either
* [set environment variables during build](https://github.com/wangqr/Aegisub/blob/dev/.travis.yml#L75-L79), or
* [force link them](https://github.com/Aegisub/Aegisub/#os-x).

## Issue with wxOSX

The wxWidgets 3.0 has multiple bugs on macos. You will be able to build and run with wxWidgets 3.0.x provided by homebrew, but there will be glitches in the user interface. The most severe one I met was the wxSpinCtrl not showing up. This can be solved by upgrading wxWidgets to 3.1. After you have installed wxmac using homebrew, follow these steps to upgrade it:

* Open `/usr/local/Homebrew/Library/Taps/homebrew/homebrew-core/Formula/wxmac.rb` with a text editor
* Make the following changes:
```diff
diff --git a/Formula/wxmac.rb b/Formula/wxmac.rb
index 66a123876a..dad72a2f06 100644
--- a/Formula/wxmac.rb
+++ b/Formula/wxmac.rb
@@ -1,10 +1,13 @@
 class Wxmac < Formula
   desc "Cross-platform C++ GUI toolkit (wxWidgets for macOS)"
   homepage "https://www.wxwidgets.org"
-  url "https://github.com/wxWidgets/wxWidgets/releases/download/v3.0.5.1/wxWidgets-3.0.5.1.tar.bz2"
-  sha256 "440f6e73cf5afb2cbf9af10cec8da6cdd3d3998d527598a53db87099524ac807"
+  url "https://github.com/wxWidgets/wxWidgets/releases/download/v3.1.3/wxWidgets-3.1.3.tar.bz2"
   head "https://github.com/wxWidgets/wxWidgets.git"

+  patch do
+    url "https://github.com/wxWidgets/wxWidgets/commit/53c5ebedca8219fd2c6c7b505c49dfe202286f4c.patch"
+  end
+
   bottle do
     cellar :any
     sha256 "4fdfe968d1a5cb02e4a7e471da8e2720acd5115a4ea8c4d37e50868ba902dbeb" => :catalina
@@ -43,8 +46,8 @@ class Wxmac < Formula
       "--disable-precomp-headers",
       # This is the default option, but be explicit
       "--disable-monolithic",
-      # Set with-macosx-version-min to avoid configure defaulting to 10.5
-      "--with-macosx-version-min=#{MacOS.version}",
+      # Set macosx-version-min to 10.10 if you are building package for distribution
+      "--with-macosx-version-min=10.10",
     ]

     system "./configure", *args
```
* Save and quit text editor
* Upgrade by running `brew reinstall --build-from-source wxmac`

# Additional build target on macOS

There are 2 additional build target for `make` on macOS.

* `make osx-bundle` will create Aegisub.app in the same folder,
* `make osx-dmg` will create a dmg for distribution.

## Issue with freezing menubar

If you run `src/aegisub` from command line after build, the menubar may freeze, and clicking has no effect. This can be temporarily solved by switching to another window, and switch back to Aegisub window. This issue should not happen if you have build Aegisub.app and started the app from Finder.