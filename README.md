# Ancient [Qalculate](https://qalculate.github.io/) Units

This repo is a collection of `.xml` files defining additional, ancient units for Qalculate. You can clone this repository and symlink individual files from it to the following directories on the different platforms:

- `~/.local/share/qalculate/definitions/` on GNU/Linux
- `%AppData%\qalculate\definitions\` on MS Windows
- `~/Library/Application Support/qalculate/definitions/` on MacOS

> [!IMPORTANT]
> If you added files to your `defenitions` directory and you don't see them showing up in Qalculate, you can force it to start a new instance with (e.g) `qalculate-gtk --new-instance`.

## Credit & Sources

The idea was raised in [this libqalculate issue](https://github.com/Qalculate/libqalculate/issues/927), and the units' source are mentioned in comments inside the `.xml` files. [Claude](https://claude.ai) has written the `.xml` files themselves. The `<names>` it used are debatable, and can be changed (pull requests are welcome!).
