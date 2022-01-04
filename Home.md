__TOC__

=Welcome to ForkBoard Wallet Tool!=
Are you already using ForkBoard?  This tool addresses one of the most time consuming steps associated with using ForkBoard, getting all of your wallet addresses into the tool.

=What is it?=
It's is a simple, lightweight dashboard application that can extract your used wallet addresses of Chia and any other forks currently supported by [https://AllTheBlocks.NET AllTheBlocks.NET] (ATB).  This tool must be installed and ran from the machines running your full nodes.  The app is written in ElectronJS with UI built on jQuery/Bootstrap and it's compatible with Windows, Linux and MacOS.  Once the tool extracts your wallet addresses, it can export a file that can then be imported into ForkBoard v1.0.1 or higher.  If you are running ForkBoard in MacOS, but your nodes are running in Windows or Ubuntu, that's no issue as the exported file is platform agnostic.  You just need to get the file from your node to the machine running ForkBoard in whatever method you prefer (Copy/Paste, Google Drive, Dropbox, etc.).

=Why a separate tool?=
The decision was made primarily out of concern for user security.  Due to the nature of this tool, it requires features that enable it to run queries against your wallet db.  Some users aren't going to need this tool and/or be comfortable with using a tool that has this capability, so I didn't want to embed this into ForkBoard.  For those interested, the single query is on line 203 in /src/main.js.
<pre>SELECT puzzle_hash, wallet_type, wallet_id, used FROM derivation_paths WHERE used = 1</pre>

=How do I get it?=
After installation, join us on [https://discord.gg/pW9nNDt8 Discord].

==Windows Users== 
Download the latest EXE release from the [https://github.com/aaroncarpenter/fork-board-wallet-tool/releases ForkBoard Wallet Tool] repo.  All required software packages are included in the EXE so just install and GO.  
==MacOS Users [COMING SOON]== 
Download the latest DMG release from the [https://github.com/aaroncarpenter/fork-board-wallet-tool/releases ForkBoard Wallet Tool] repo.  All required software packages are included in the DMG so just install and GO.  
==Ubuntu Users==
Download the latest DEB release from the [https://github.com/aaroncarpenter/fork-board-wallet-tool/releases ForkBoard Wallet Tool] repo.  All required software packages are included in the DEB so just install and GO.  When first try opening the app and it doesn't load, you may need to grant your user permissions to the /usr/lib/forkboardwallettool directory.
<pre>sudo chmod -R a+rwx /usr/lib/forkboardwallettool/</pre>  
==Everyone else==
For other flavors of Linux, use NPM and electron-packager to build it from the source code.

=Shout Outs!=

=Screenshots=

