index.html: ARTICLE.md _template.html
	pandoc --from=gfm --to=html5 --template=./_template.html ARTICLE.md -o tmp.html
	mv -f tmp.html $@
