# Fun and useful `.zshrc`
This is based on [ZephyFoxy's .zshrc file](https://github.com/purpl3f0xsecur1ty/useful_random_stuff/blob/main/.zshrc), but I added lolcat and some other fun stuff you might like.
<br>You still get the eth0, tun0, and wlan0. I added the Virtual Hacking Lab's ppp0. <br>It was a ton of fun making this, and I hope you enjoy using it.

## Image of what it looks like :)

![](https://github.com/user-attachments/assets/2e37f8c0-aa3a-4bf3-98b5-c7181d5c1ad6)


## Install Instructions
I use Kali so I know this definitaly works with that. 
If you run into issues on other distros you can make an [issue](https://github.com/Pho3nix-Jacki3/zshrc-with-ip/issues) and I'll look into it.

### 1. Set your kali to halloween.. u can change the settings later.. but they're pretty cool..
```bash
mv ~/.zshrc ~/.zshrc.old && wget https://raw.githubusercontent.com/blue-pho3nix/zshrc_with_ip/refs/heads/main/.zshrc -O ~/.zshrc
```

### 2. Change your terminal colors to `Catppuccin Macchiato`
Install terminator
```
sudo apt install terminator
```

Set terminator to your default terminal in `Default Applications`

Open a terminator terminal

Install Gogh dependencies
```
sudo apt-get install dconf-cli uuid-runtime
```

Run Gogh
```
bash -c "$(wget -qO- https://gogh.website/gogh)"
```

Enter 
```
222
```

Press enter when it says "Enter profile to update/create [default]:"
Close the terminal and open a new one to see the new colors.
Right click > Preferences to change other things..

---

## Info on use

If you start a VPN or WIFI connection you'll need to source your `~/.zshrc` file to see it. You can do this by just running 

```
source ~/.zshrc
```

That's it! Have fun y'all. :)
