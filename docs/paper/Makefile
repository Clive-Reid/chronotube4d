TEX_BIN := $(shell if [ -d "$(HOME)/Library/TinyTeX/bin/universal-darwin" ]; then echo "$(HOME)/Library/TinyTeX/bin/universal-darwin"; elif [ -d "/Library/TeX/texbin" ]; then echo "/Library/TeX/texbin"; fi)
ifneq ($(TEX_BIN),)
export PATH := $(TEX_BIN):$(PATH)
endif

.PHONY: pdf clean

pdf:
	pdflatex -interaction=nonstopmode -halt-on-error main.tex
	bibtex main
	pdflatex -interaction=nonstopmode -halt-on-error main.tex
	pdflatex -interaction=nonstopmode -halt-on-error main.tex
	cp main.pdf ChronoTube-4D.pdf
	rm -f main.pdf main.aux main.blg main.brf main.log main.out

clean:
	rm -f main.pdf main.aux main.blg main.brf main.log main.out main.synctex.gz
