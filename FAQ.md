# How to add a custom search engine?
- You need to create a file in `.config/nbrowser/search/` directory with the name of the **keyword** you want it to be called with.
- in that file you need to create `nbrowser_search()` function which **receive** the search query and then use it to construct an **URL**

this is a sample example of duckduckgo search engine saved in `.config/nbrowser/search/ddg`
```bash
nbrowser_search(){
	echo "http://duckduckgo.com/?q=$@"
}
```
now if i called `nbrowser` and typed `?ddg music` it well open `http://duckduckgo.com/?q=music`
```
# pro tips:
- you can symlink that file, and then call the same search engine using different keywords
  like (ddg -> duckduckgo), (git -> github) ...
- you can use parts of the search query as condition to construct different urls
  like if it start with '-p' return pictures url, "-v" for videos, "-n" for news... 
```