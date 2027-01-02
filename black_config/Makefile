CONFIG_DIR := $(HOME)/.config

.PHONY: all pre_make_build make_build setup_config

all: make_build setup_config

pre_make_build:
	cp config.h .dwm 
	echo "pre make build success..." 

make_build: pre_make_build
	cd .dwm && sudo make clean install
	echo "make build success..." 

$(CONFIG_DIR):
	mkdir -p $(CONFIG_DIR)

setup_config: $(CONFIG_DIR)
	cp -r kitty $(CONFIG_DIR)
	cp .xinitrc $(HOME)
	


