_**In the name of Allah**_

# MWXpy Documentaion

#### Installtion

`pip install mwx`

#### Functions

_function_ **rwjson(path,content=None)** :

A simple tool for reading & writing JSON files in a very easy way!

Returns a dict including data of targeted JSON file if `content` = `None` or `False`.

Writes content(If it is a dict) into the targeted JSON file.

_variable_ **path** :

The path of JSON file.(relative or absolute)

Must be string.

Must be address of a file if not it will raise a `FileNotFoundError`.

Must end with `.json` if not it will raise a `ValueError`.

_variable_ **content** :

Data that you want to write in JSON file

Must be `None` or `Flase` if you want to read the JSON file; so don't do any thing with that if you want to read the JSON file (i.e: `mwx.rwjson('path/to/file.json')`)

Must be a `dict` if you want to write data in target JSON file if not(if it's not `dict` or 'None') it will raise a `TypeError`

_function_ **browse(path,show_hidden_files = False)** :

A very good file explorer

Returns the information of files that exist in target directory in this way(i.e):

{'drives': [], 'folders': [{'name':'test1','type':'folder'},{'name':'test2','type':'folder'}], 'files': [{'name':'test.py','type':'python'}], 'links': [], 'unknowns': []}

_variable_ **path** :

Path of target directory.(relative or absolute)

Must be string

Must be path of a directory if not it will raise a `ValueError`.

_variable_ **show_hidden_files** :

If `True` the result will include Unix hidden file(starting with `.`) and if not result won't include.

It is `False` by default

**Supported file types:**

extentions = {
                "css": [
                    ".css",
                    ".sass",
                    ".scss"
                ],
                "database": [
                    ".db",
                    ".sqlite3",
                    ".sqlite",
                    ".sql"
                ],
                "html": [
                    ".html",
                    ".htm"
                ],
                "image": [
                    ".png",
                    ".jpg",
                    ".jpeg",
                    ".svg",
                    ".bmp",
                    ".webp",
                    ".ico"
                ],
                "zip": [
                    ".zip",
                    ".rar",
                    ".tar",
                    ".taz",
                    ".tar.xz"
                ],
                "video": [
                    ".mp4",
                    ".avi",
                    ".wmv",
                    ".mkv",
                    ".gif",
                    ".ogg",
                    ".vob",
                    ".flv",
                    "webm",
                    ".ogv",
                    ".mov",
                    ".3gp",
                    ".m4v"
                ],
                "audio": [
                    ".mp3",
                    ".wav",
                    ".m4a",
                    ".ogg",
                    ".wma",
                    ".mp4a"
                ],
                "python": [
                    ".py"
                ],
                "txt": [
                    ".txt"
                ],
                "javascript": [
                    ".js"
                ],
                "json": [
                    ".json"
                ],
                "php": [
                    ".php"
                ],
                "pdf": [
                    ".pdf"
                ],
                "bash": [
                    ".sh"
                ]
            }

They are in this way: {"type1":[".extention1","extention2"],"type2": ...

Other types: file(for unsupported file types) folder(for folders) drive(for drives) link(for links) unknown(for unknowns)

_function_ **cprint(color,text)**

This function prints the ```text``` painted with ```color``` in command line

_variable_ **color**

It is the color of text that you want to print in terminal.

Must be ```str``` if not it will raise a ```TypeError```.

Must be one of following items if not it will raise a ```ValueError```: ```RED``` ```CYAN``` ```BLUE``` ```YELLOW``` ```MAGENTA``` ```WHITE``` ```GREEN```

_variable_ **text**

It is the text that you want to print in terminal.

i.e: ```mwxpy.cprint('GREEN','In the name of Allah')``` will print a Green ```In the name of Allah``` in terminal.