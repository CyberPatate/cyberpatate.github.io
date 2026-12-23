.PHONY: all pdf html serve clean

all: pdf html

pdf:
	./build-pdf.sh ../user-guide.pdf

html:
	cd .. && zensical build --clean

serve:
	cd .. && zensical serve

clean:
	rm -f ../user-guide.pdf
	rm -rf ../site ../.cache
