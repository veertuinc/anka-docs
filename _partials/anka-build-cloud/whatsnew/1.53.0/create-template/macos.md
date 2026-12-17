**Source** is **Version** or **IPSW URL**.

**Version** lists macOS versions from the selected node (`anka create --list`). The node refreshes that list about every 30 minutes. Each entry shows the version, the build, and the post date. **latest** uses the newest version on that node.

An IPSW URL must use `http` or `https`, and the path must end in `.ipsw`. Do not put a username or password in the URL. The host cannot be localhost, a loopback address, a link-local address, or a cloud metadata host.
