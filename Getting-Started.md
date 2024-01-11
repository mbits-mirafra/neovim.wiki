**	1. Install nvim from official place:**

	(How to keep nvim updated?)
	curl -LO https://github.com/neovim/neovim/releases/latest/download/nvim.appimage
	chmod u+x nvim.appimage
	./nvim.appimage
	mkdir ~/bin/
	mkdir ~/bin/nvim
	mv ~/Downloads/nvim.appimage ~/bin/nvim
	setenv PATH $PATH\:$HOME/bin/nvim\:
	alias nvim 'nvim.appimage'
	nvim --version
	
**	2. Download fonts:**
	
	Search for other fonts name from:
	https://www.nerdfonts.com/font-downloads
	https://www.programmingfonts.org/#oxproto
	
	
	curl -OL https://github.com/ryanoasis/nerd-fonts/releases/latest/download/JetBrainsMono.tar.xz
	tar -xvf JetBrainsMono.tar.xz

curl -OL https://github.com/ryanoasis/nerd-fonts/releases/latest/download/0xProto.tar.xz
tar -xvf 0xProto.tar.xz
	
	mkdir ~/.local/share/fonts
	cp *.ttf ~/.local/share/fonts/
	
	fc-cache -f -v (refreshing the terminal with fonts)
	fc-list | grep Proto (to check if the fonts are visible)
	fc-list | grep Jet
	
**	3. Get the configuration**   
	git clone git@github.com:mbits-mirafra/neovim.git
cp neovim/nvim ~/.config/ -r
