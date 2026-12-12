# Fun and useful `.zshrc`
This is based on [ZephyFoxy's .zshrc file](https://github.com/purpl3f0xsecur1ty/useful_random_stuff/blob/main/.zshrc), but I added lolcat and some other fun stuff you might like.
<br>You still get the eth0, tun0, and wlan0. I added the Virtual Hacking Lab's ppp0. <br>It was a ton of fun making this, and I hope you enjoy using it.

## Image of what it looks like :)

![](https://github.com/user-attachments/assets/4bf7e402-17f2-4848-a622-f1f01c396cdb)


## Install Instructions
I use Kali so I know this definitaly works with that. 
If you run into issues on other distros you can make an [issue](https://github.com/Pho3nix-Jacki3/zshrc-with-ip/issues) and I'll look into it.

### 1. Set your kali to halloween.. u can change the settings later.. but they're pretty cool..
```bash
kali-undercover --halloween
```

### 2. Change your `~/.config/zshrc-undercover` file: 
```python
# Getting IP addresses to add to prompt
IP0=$(ip -4 addr | grep -v 127.0.0.1 | grep -v secondary | grep ppp0 | grep -Po "inet \K[\d.]+") # Get VHL IP if connected
IP1=$(ip -4 addr | grep -v 127.0.0.1 | grep -v secondary | grep eth0 | grep -Po "inet \K[\d.]+") # Get normal interface, may need to be changed
IP2=$(ip -4 addr | grep -v 127.0.0.1 | grep -v secondary | grep tun0 | grep -Po "inet \K[\d.]+") # Get VPN IP if connected
IP3=$(ip -4 addr | grep -v 127.0.0.1 | grep -v secondary | grep wlan0 | grep -Po "inet \K[\d.]+") # Get Wireless IP if connected

# Create prompts based on which interfaces are found
if [ $IP0 ]; then
        VHL="%F{blue}(B%F{magenta} $IP0%b%F{blue})-"
else
        VHL=""
fi

if [ $IP1 ]; then
        LOCAL="%F{blue}(%B%F{magenta} $IP1%b%F{blue})-"
else
        LOCAL=""
fi

if [ $IP2 ]; then
        VPN="%F{blue}(%B%F{magenta} $IP2%b%F{blue})-"
else
        VPN=""
fi

if [ $IP3 ]; then
        WIFI="%F{blue}(%B%F{magenta}直$IP3%b%F{blue})-"
else
        WIFI=""
fi

prompt_symbol='🖤'   
        PROMPT=$'%F{blue}┌──${debian_chroot:+($debian_chroot)─}${VIRTUAL_ENV:+($(basename $VIRTUAL_ENV))─}(%B%F{magenta}%n'$prompt_symbol$'%m%b%F{blue})-'$VHL$LOCAL$VPN$WIFI'[%B%F{blue}%(6~.%-1~/…/%4~.%5~)%b%F{blue}]
└─%B%(#.%F{magenta}#.%F{magenta}$)%b%F{reset} '


echo
sleep .05
echo -e "         \e[0;37m█████████████"
sleep .05
echo -e "      \e[0;37m██████████\e[1;37m█████████"
sleep .05
echo -e "    \e[0;37m████████\e[1;37m███████████████"
sleep .05
echo -e "    \e[0;37m████\e[0;40m    \e[1;37m███████\e[0;40m    \e[1;37m████\e[0m"
sleep .05
echo -e "    \e[0;37m███\e[0;40m      \e[1;37m█████\e[0;40m      \e[1;37m███\e[0m"
sleep .05
echo -e "    \e[0;37m███\e[0;40m      \e[1;37m█████\e[0;40m      \e[1;37m███\e[0m"
sleep .05
echo -e "    \e[0;37m████\e[0;40m    \e[1;37m███ ███\e[0;40m    \e[1;37m███\e[0;37m█\e[0m"
sleep .05
echo -e "     \e[0;37m█████\e[1;37m████ █ ██\e[0;37m████\e[1;37m██\e[0;37m█"
sleep .05
echo -e "      \e[0;37m█████\e[1;37m███\e[0;37m█\e[1;37m█\e[0;37m█\e[1;37m██████\e[0;37m██"
sleep .05
echo -e "       \e[0;37m███  ██\e[1;37m  ██  █\e[0;37m█ █"
sleep .05
echo -e "         \e[0;37m█   \e[1;37m█  █   \e[0;37m█"
sleep .05
echo -e "             \e[0;37m█"
sleep .05
echo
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
