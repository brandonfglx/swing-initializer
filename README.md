<div align="center">
	<h1>swing-initializer</h1>
	<h2>A simple Java program that generates template code for Swing applications</h2>
</div>

> [!NOTE]
> `swing-initializer` is made using [`jpak`](https://github.com/brandonfglx/jpak), a non-standard package manager. See [Building From Source](#building-from-source) for more information.

## Quick Start
 1. Head to [Releases](https://github.com/brandonfglx/swing-initializer/releases/latest) and download the archive that corresponds with your operating system and CPU architecture.
 2. Extract the executable binary from the archive for your operating system
 3. (macOS only): Remove the quarantine from the app: `xattr -d com.apple.quarantine swing-initializer.app`
 4. Launch the application using the terminal: `./swing-initializer`

Hooray, you have started `swing-initializer`! Play around with whatever UI you would like to create.

## Building From Source
`swing-initializer` utilizes a non-standard project manager, [`jpak`](https://github.com/brandonfglx/jpak). You must first install `jpak` before attempting to build and package `swing-initializer`.

Once `jpak` is installed, do the following:
 1. Clone the repository using git
 2. Optional: Call `jpak build` to compile `.class` files or `jpak run` to compile and run `swing-initializer`
 3. Package `swing-initializer` by calling `jpak pak` (this builds a platform-specific application)
 4. Use your built package

## License
`swing-initializer` is licensed under [GNU General Public License Version 3](./LICENSE).