`nbrowser` uses a simple shell-based config file, which is located in `$HOME/.config/nbrowser/config`.
> if the file does not exist, just create it

## Variables
```
NBROWSER_DEFAULT_SEARCH   Default search engine to use. (default: duckduckgo)
NBROWSER_PDF_VIEWER       Pdf Viewer to use when opening pdf files.
NBROWSER_HTML_EDITOR      TEXT Editor to use when opening html files.
NBROWSER_PLAYER           Player to use when playing a video. (default: mpv, vlc)
NBROWSER_DOWNLOADER       Downloader to use when downloading a video. (default: yt-dlp, youtube-dl)
```

`bangs` and `nbrowser` share the same shell environment, so you can add variables that needed by specific bang to the config file like `APIKEYS`...

## Functions
i made it possible to overwrite 3 functions: `_copy_to_clipboard` and `_clean_url` , `_gemini_handler`

the first one as the name indicate is used to copy text to the clipboard, the version that is included in the script use `xclip` as backend, but you may want to use something else.

the seconde function is `_clean_url` which try to remove tracking elements from URL, it is very basic, so you may want to improve it or replace it with something better (using [ClearURLs rules](https://github.com/ClearURLs/Addon#projects-that-use-parts-of-clearurls))

or if you wan't to completely disable it add this to your config file
```bash
_clean_url(){
	echo "$@"
}
```
the third one is `_gemini_handler` which handle [gemini protocol](https://gemini.circumlunar.space/), by default it just add a [proxy](https://proxy.vulpes.one/gemini/) to the start of the url, but you can change that to use a local client.

## Browsers
you can add additional browsers by adding something like this to your config file:

```bash
browser_count=$((browser_count+1))
installed_browsers[$browser_count]="Browser Name	:	path/to/browser -args"
```

the `$browser_count` variable is used to keep track of how many browsers in the list,so you don't accidentally overwrite the list

so every time you want to add a browser you need to add `browser_count=$((browser_count+1))` before it like this

```bash
browser_count=$((browser_count+1))
installed_browsers[$browser_count]="Browser1 Name	:	path/to/browser1 -args"
browser_count=$((browser_count+1))
installed_browsers[$browser_count]="Browser2 Name	:	path/to/browser2 -args"
browser_count=$((browser_count+1))
installed_browsers[$browser_count]="Browser3 Name	:	path/to/browser3 -args"
```
and this is an example of how to add a firefox profile to the list
```bash
browser_count=$((browser_count+1))
installed_browsers[$browser_count]="Firefox ProfileName	:	$(which firefox) -P profilename"
```
```
# pro tips:
- $browser_count variable actually start form 2,
  so you can add a browser to the top without overwriting any item in the list
  installed_browsers[1]="Default Browser	:	path/to/browser -args"
- you can also use installed_browsers[0] by I suggest to keep it to special action like opening an html file or a pdf
- when adding a browser, before and after the colon (:) those are not spaces but tabs (\t), one tab before colon and one after
```
## Search Engines
there is two ways to add search engines to `nbrowser`

the sample one is to add a variable to the `ENGINES` array in your config file that is used to construct an *URL*

this is a sample example of duckduckgo search engine that can be called by typing `?ddg search query`
```
ENGINES["ddg"]="http://duckduckgo.com/?q="
```
the other one [see here](https://github.com/MyOS-ArchLinux/nbrowser/wiki/FAQ#how-to-add-a-custom-search-engine)

```
# pro bangs
if you are lazy like me , you can add all duckduckgo shortcuts by using engines.json file

wget https://duckduckgo.com/bang.js -O $HOME/.config/nbrowser/engines.json
```