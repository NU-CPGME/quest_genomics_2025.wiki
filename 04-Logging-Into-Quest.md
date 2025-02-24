**February 2025**

*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)*  

---

### Set up ssh key on your computer to log in to Quest without a password

Enter these commands in a terminal on your own computer, <b>NOT while logged into Quest</b>:  
(Replace `<netid>` with your own NetID)

```
ssh-keygen -t rsa -b 4096
ssh-copy-id <netid>@quest.it.northwestern.edu
```

---

### Useful tweaks and shortcuts

Add these to your `~/.bashrc` file on Quest or your own computer (`~/.zshrc` if on newer Mac). Log out and back in again after changing the `.bashrc` file or use the commmand `source ~/.bashrc` to implement the changes. 

This function allows you to view tab-separated data files (.tsv) in the terminal in evenly-spaced columns.
```
function pretty_tsv {
    column -t -s $'\t' "$@"
}
```

This function provides more information from the squeue command on Quest:

```
alias my_squeue='squeue --format="%.18i %.9P %.30j %.8u %.8T %.10M %.9l %.6D %R" --me'
```

### Nano syntax highlighting

If you are editing files in Nano on quest it is nice to be able to have syntax highlighting available. Syntax highlighting, or syntax coloring, is used to distinguish parts of source code using color. It can draw attention to syntax errors or other problems with code. It's also a bit prettier!

Without syntax highlighting:

<img src="images/without_sh.png">

With syntax highlighting:

<img src="images/with_sh.png"> 

To use syntax highlighting for nano, you can install [nanorc](https://github.com/scopatz/nanorc). 

```
curl https://raw.githubusercontent.com/scopatz/nanorc/master/install.sh | sh

echo "include $install_path/*.nanorc" >> ~/.nanorc
```

If you ever want to go back to boring nano, then just delete the .nanorc file: `rm ~/.nanorc` and log back in to Quest. 

---

# [Back to table of contents](Home)

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.