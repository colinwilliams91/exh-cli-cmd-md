```ts
this is a cataloging of commands and shortcuts i have found useful along my coding journey
-
ctrl + f to search for the cli term you are looking for (annotated w/ keywords and descriptions)
-
search using the roman numeral indexed legend for system or technology lookup
```

| Index | Technology         | System           |
| :---: | ------------------ | ---------------- |
|   I   | Visual Studio Code | IDE              |
|  II   | Visual Studio      | IDE              |
|  III  | Bash               | Terminal         |
|  IV   | Powershell         | Terminal         |
|   V   | Command Prompt     | Terminal         |
|  VI   | Oh My Zsh!         | Terminal         |
|  VII  | Node               | Framework        |
| VIII  | .Net               | Framework        |
|  IX   | CSS                | Framework        |
|   X   | Linux              | Operating System |
|  XI   | Windows            | Operating System |
|  XII  | SQL                | DB               |
| XIII  | Cron               | Misc.            |
|  XIV  | Postman            | Misc.            |
|  XV   | Tree               | Misc.            |
|  XVI  | Git                | Misc.            |
|  XVII | Agents             | Framework        |
| XVIII | Diagrams           | Misc.            |
|  XIX  | Package.json/npm   | Misc.            |
|  XX   | Tooling Misc.      | Misc.            |
|  XXI  | Vim/NVim           | IDE              |

---
---

# :: IDE ::
---

# I. VSCode
`shortcuts WHEN clause context keys`
https://code.visualstudio.com/api/references/when-clause-contexts#available-context-keys

`Navigate through sidebar/explorer panes`
```TS
ctrl + q
```

`Go to last Edit`
```TS
ctrl + K, ctrl + Q
```

`command palette`
```ts
ctrl + shift + p
```

`Jump to Symbols (objects)`
```TS
ctrl + p @ ... // search in file
ctrl + p # ... // search in workspace
```

`Fuzzy search workspace` (like SQL LIKE %)
```TS
ctrl + p % ... // searches by char/string in realtime
```

`allow dotnet to find its own path`
```powershell
# open VSC settings
ctrl + , 
# search "existingDotnetPath"
# clear out the "Shared Existing DotNet Path"
# e.g. remove C:\Program Files\dotnet\dotnet.exe
```

`enable psehll integrated terminal enhancements (preferences settings json)`
```ts
"terminal.integrated.suggest.enabled": true
```

`ScreenCast Mode (great for presentations)`
```ts
ctrl + shift + p
// type "screencast"
// select Developer Toggle Screencast Mode
```

`Clear command suggestions for integrated terminal (for powershell can reduce time to activate shell from ~600ms -> ~50ms`
```ts
ctrl + shift + p
Terminal: Clear Suggest Cache
```

`open file "side by side" (in new panel)`
```ts
ctrl + \
```

`open file in second panel`
```ts
ctrl + enter
```

`focus file explorer panel`
```ts
ctrl + 0 // <<-- 1, 2, 3 etc.. == panels
```

`search file explorer`
```ts
ctrl + p
```

`focus terminal`
```ts
ctrl + `
```

`focus source control view`
```sh
ctrl + shift + g
```

`check for changed settings`
```ts
ctrl + shift + p // cmd palette
// search by "@modified"
// this will filter only settings
// you have made changes to
```

`inside terminal to do "reverse lookup history" (commands entered)`
```ts
ctrl + r
```

`open/close sidebar`
```ts
ctrl + b
```

`goto/go to definition`
```ts
fn + f12 // or ctrl + left click
```

`goto/go to references`
```sh
shift + fn + f12
```

`select current line`
```sh
ctrl + l
```

`open markdown preview`
```sh
ctrl + shift + v
```

`Side by side Markdown edit and preview`
```sh
ctrl + k, v # ctrl + k, then release, press v
```

`change coding language` (inside text editor)
```sh
ctrl + k, m # release ctrl + k, then press m
```

`copy file relative path`
```ts
ctrl + k, ctrl + shift + c
```

`go to line #`
```ts
ctrl + shift + p
:# 
// backspace the > then :number
```

`navigate history (tabs?)`
```sh
ctrl + tab
alt + left # navigate back
alt + right # navigate forward
```

`navigate to specific line`
```sh
ctrl + g
```

`add additional cursors to all occurrences`
```sh
ctrl + shift + l
```

`replace all occurrences in the open file`
```typescript
ctrl + h
```

`ctrl + K + M` --> "change language mode" --> JSON to format JSON stringified object grabbed from browser

`JavaScript Console Debugging`
```js
console.log({object}) /* will print as console.log("object:": { ... }); */  
  
console.dir(object, {depth: null}) /* will print all of the data rather than compared to console.log which only returns top level, not nested data */
```

# II. Visual Studio

`run application`
```sh
ctrl + fn + f5 # <<-- default run
fn + f5 # <<-- debug run (slower)
```

`build project`
```C#
ctrl + shift + b
```

`open breakpoints window`
```C#
ctrl + alt + b
```

`open terminal (View.Terminal) shortcut added`
```sh
ctrl + shift + t
```

`quick launch`
```sh
ctrl + q # search commands keywords e.g: "new"
```

`extract code snippet to new Method`
```C#
// highlight target code
ctrl + r, ctrl + m
// this will move the highlighted code to a new method with this signature:

// private void NewMethod()
// the targeted code will be the body of this new method
```

`multiline comment`
```sh
shift + alt + a # multi line /* */

ctrl + k, ctrl + / # single line (can be multi) //

ctrl + k, ctrl + c # alternate single line comment
ctrl + k, ctrl + u # uncomment
```

`see all references`
```C#
alt + 2 // <<-- shows where used
```

`<summary></summary> C#Docs`
```C#
/// <-- will auto populate this...
/// <summary>
/// Comment goes here
/// </summary>

// e.g.
/// <summary>
/// Comment goes here
/// </summary>
///
```
### Create
`create a new file in project`
```sh
shift + fn + f2 # with Add New File extension
---
ctrl + shift + a
ctrl + n # alternate option
ctrl + shift + n # new project
```

`create new Class in project` (custom) (j === insert)
```c#
ctrl + shift + j, c // release then press c
```

`create new Interface in project` (custom) (j === insert)
```c#
ctrl + shift + j, i // release then press i
```

`link proj dependencies, link proj as reference`
```C#
cd \IntoProj
dotnet add reference ..\ParentProj\Proj.csproj
// find the .csproj level to link
// requires dotnet sln command to be complete..
```

`link VS solution files dotnet sln`
```C#
cd .. // cd to root or whatever .sln level you want to link to
dotnet sln add YourProj\WithSolution.csproj
```

`format`
```sh
ctrl + k, ctrl + d # formats entire DOCUMENT (d = doc)
ctrl + k, ctrl + f # formats selection (f = format)
```
### Navigate

`focus text editor`
```sh
esc # literally, just hit escape once...
```

`navigate tabs | close tabs`
```sh
ctrl + tab # next tab
ctrl + shift + tab # prev tab
ctrl + fn + f4 # close active tab
alt + w + l # close all tabs
```

`navigate to solution explorer`
```sh
ctrl + alt + l # ctrl + tab navigate tabs here too
ctrl + ; # to solution explorer w/ search bar
```

`go to line start`
```sh
fn + k # k === "home"
ctrl + / + leftArrow # Edit.LineStart
```

`go to line end`
```sh
fn + , # , === "end"
ctrl + / + rightArrow # Edit.LineEnd
```

`go to Class(?)`
```C#
ctrl + click // highlighted class
```

`search file name`
```sh
ctrl + ; # type name of file to find
```

`Go To`
```sh
ctrl + g # go to line
fn + f12 # go to definition
ctrl + fn + f12 # go to declaration
ctrl + d # go to next (highlighted selection)
```

`Go To All` (NICE)
```sh
ctrl + t # backspace to clear out "symbol"
```

`navigate back to prev window`
```sh
ctrl + -
```

`find closing brace`
```sh
ctrl + ]
```

`open toolbox`
```sh
ctrl + alt + x
```

`multi cursor edit (also in Edit menu)`
```C#
ctrl + alt + click // add 2nd caret
ctrl + alt + dbl-click // add 2nd word selection
ctrl + alt + click + drag // add 2nd selection
shift + alt + . // add next matching text
shift + alt + ; // add all matching text
shift + alt + , // rm last selected occurence
shift + alt + / // skip next matching occurence
alt + click // add a box selection
esc OR click // clear all selections
```

`add cursor above/below`
```sh
ctrl + alt + upArrow
ctrl + alt + downArrow
```

`collapse/expand code blocks`
```sh
ctrl + m, ctrl + m
```

`replace`
```sh
ctrl + h
```

`replace all occurrences`
```sh
alt + a # once you have entered what you would like to sub
```

`delete to...`
```sh
ctrl + delete # delete to start of word
ctrl + backspace # delete to end of word
```

`save all`
```sh
ctrl + shift + s
```

`view in browser`
```sh
ctrl + shift + w
```

`bookmark` (_a keyboard chord is multiple shortcuts in a row_)
```sh
ctrl + k, ctrl + k
```
- `View >> Bookmark Window` to view all Bookmarks

`next split pane`
```sh
fn + f6
```

`collapse markup element (html)`
```C#
ctrl + m, ctrl + m
```
### Debugger:
`add breakpoint (highlight line first)`
```sh
fn + f9 # <<-- press again to remove
```
`continue to next breakpoint (inside debugger)`
```sh
fn + fn5
```
`step over (inside debugger)`
```sh
fn + f10
```
`step into method (inside debugger)`
```sh
fn + f11
```
`step out of method (if accidentally stepped in)`
```sh
shift + fn + fn11
```
`exit debugger`
```sh
ctrl + shift + fn + f5
```

`replace (find and replace)`
```
ctrl + h
```

`rename all properties`
```sh
ctrl + r, ctrl + r
```

`solution explorer (folder explorer)`
```
ctrl + alt + l
```

`copyLinesDown (without VSCode extra mappings`
```
ctrl + d
```

`alternate copyLinesDown option`
```sh
# without any selection
ctrl + e
ctrl + v
alt + up/down # <<-- to move
```

`extensions with .user will not get checked-in`
```
httpenv.json.user
```

`auto fix suggestions`
```sh
alt + enter
```

`open Test Explorer`
```sh
ctrl + e, t
```

`run tests`
```C#
ctrl + r, t // runs selectred
ctrl + r, a // runs all tests
ctrl + r, l // "repeat last run"
```
### Refactor
`extract method`
```C#
ctrl + r, ctrl + m
```

### Object Browser
```sh
ctrl + alt + j
```
- `ctrl + click` on `var` or `type identifier` to open object definition, which will show all attributes and methods on datatype "constructor" parent object ("`struct`" in C#) (available methods)

### Code Snippets (inside VS)
- enter these aliases inside your IDE text editor
`Console.WriteLine()`
```sh
cw # press tab twice
```
`public CodeSnippetExamples() { }` "Constructor"
```sh
ctor # press tab twice
```
`public string LastName { get; set; }` "Property"
```sh
prop # press tab twice
propfull # <-- creates FULL prop w/ getter & setter
```
`try { } catch (Exception) { throw; }` try/catch block
```sh
try # press tab twice
tryf # try/finally block
```
- instantiate the Exception inside `catch (... ex)`
`for loop`
```sh
for # press tab twice
forr # for loop decrement
```
`foreach loop` including collection
```sh
var names = new List<string>();
foreach # press tab twice
```
- will output: `foreach (var name in names) { }`
`while loop`
```sh
while # press tab twice
```
`do { } while (true);`
```sh
do # press tab twice
```

`populate snippets from context menu`
```sh
ctrl + k, ctrl + x
# for example, surround With or e.g. Wrap {} w/ braces
```

### Unity in VS

`view Unity Project Explorer`
```c#
alt + shift + e
// filters sln/proj to unity files
```

---
---

# :: TERMINAL ::
---

# III. Bash
`following are bash specific`

`restart shell process and reload profile`
```sh
exec $SHELL -l
```

**Explorer Windows File System** (so helpful connecting sub-system partition to main OS)
`open windows file explorer GUI for WSL`
```sh
explorer.exe .
```
##### How to `echo` or `cat` write to a file with Bash:
```bash
cat >> /path/to/existingFile.text<< EOF
some text line 1
some text line 2
some text line 3
EOF
```
switch `cat >>` to `cat >` to create a file instead of append
```bash
cat > /path/to/newFile.text<< EOF
some text line 1
some text line 2
some text line 3
EOF
```

`(( expression ))` <-- this will execute/perform an expression

`print BASH env`
```sh
printenv
```

`echo variables` (example how to access vars in BASH)
```sh
echo $LANG # <-- LANG env var (bash)
```

`$RANDOM in BASH will create a random number`
```sh
echo $RANDOM # <-- 22024 : between 0 and 32767
```

```sh
I=0 # <-- passing this in the terminal will persist a var
(( I++ )) # <-- I will now become 1 and persist
# we don't need to prepend $ for vars in (( expression ))
```

`this will print expressions for (( expression )) operations`
```sh
help let
```
##### `View file "long" with permissions list`
```sh
ls -l
```

`-rw-r--r--` in front of the file indicates the permissions: **`r` = read, `w` = write, `x` = execute**
**output:** `-rwxr-xr-x` <-- see **`x`** by 3 different "users" (all users can execute now)
##### `Give executable permissions to a file`
```sh
chmod +x filename.whatever
```

`man` command is "manual" (like `help`)
```sh
man bash # <-- prints manual for bash
man sleep # <-- prints manual for sleep (binary)
```

**`-e` flag needed for special characters**
```sh
echo -e "\n~~ Countdown Timer ~~\n"
```

`lists root of the file system`
```sh
ls /
```
_ls /bin will list all binaries on the file system. Bash lives here: #!/bin/bash which will use bash commands. we can access other binaries or libraries here_


`lists bash commands`
```sh
help
```

`things we can pass to the bash TEST command (for testing true/false (for ifs or [[ EXPRESSIONS ]]))`
```sh
help test
```

```sh
( expression ) # <-- evaluates expression/returns value
```

```sh
help [[ expression ]] # <-- output below
```

      ( EXPRESSION )    Returns the value of EXPRESSION
      ! EXPRESSION              True if EXPRESSION is false; else false
      EXPR1 && EXPR2    True if both EXPR1 and EXPR2 are true; else false
      EXPR1 || EXPR2    True if either EXPR1 or EXPR2 is true; else false

    When the `==' and `!=' operators are used, the string to the right of
    the operator is used as a pattern and pattern matching is performed.
    When the `=~' operator is used, the string to the right of the operator
    is matched as a regular expression.

    The && and || operators do not evaluate EXPR2 if EXPR1 is sufficient to
    determine the expression's value.

    Exit Status:
    Returns success if EXPR evaluates to true; fails if EXPR evaluates to
    false or an invalid argument is given.

**`we can evaluate any expression in the BASH terminal or .sh script:`**
```sh
[[ 4 -le 5 ]] # <-- `-le` === less-than-or-equal
```

`echo $?`
```sh
echo $? # <-- prints last bash command's EXIT STATUS
0 # <-- 0 === true (0 === no errors)

[[ 4 -ge 5 ]]
echo $?
1 # <-- 1 === false (> 0 === contains errors | "false")
```

```sh
[[ 4 -ge 5 ]]; echo $? # <-- run multiple comands on single line with `;`
1 # <-- output
```

**_we can think of `0` return as TRUE but it actually means `command had 0 errors`_** (***EXIT STATUS***)

`check if a file exists (and output EXIT STATUS)` **`-a | -e`**
_THIS WILL CHECK THE FOLDER FROM WHERE THE COMMAND WAS ENTERED_
```sh
[[ -a countdown.sh  ]]; echo $?
0 # <-- output 0 if file exists
```

`to list all variables in BASH`
```sh
declare -p
```


`all variables: @ | *`
```sh
ARR=("a" "b" "c")
echo ${ARR[@]}

declare -p ARR
# --> declare -a ARR=([0]="a" [1]="b" [2]="c")
# --> -a === array
```

`Read (capture user INPUT)`

`capture user input`
```sh
read
```

`Return IP address of Windows Machine as seen from WSL VM`
```sh
ip route show | grep -i default | awk '{ print $3}'
```
### Debugging in Bash

`set -x` _at the top of a script enables debugging (printing executed commands to the terminal)_
```bash
#!/bin/bash

set -x

# Your script goes here
```

# IV. Powershell
`check the age of a file`
```powershell
Get-Item .\my-binary.exe | Select-Object Name, LastWriteTime
```

`here-string (@" ... "@) breaking multiline command`
```powershell
### if there is any whitespace before the closing `"@` e.g.:
# ...
@"
Hellow
World
 "@ # <-- needs NO space prefix
  }
} | ConvertTo-Json # ...
### script will freeze and multi-line command cannot exit
```

`get current path`
```powershell
(Get-Item .).FullName
```

`pipe to clipboard`
```powershell
(Get-Item .).FullName | Set-Clipboard
```

`print system env vars`
```powershell
Get-ChildItem Env:
# or
ls Env:
```

`compare byte-level equality (hash)`
```powershell
Get-FileHash .\my-file.html -algorithm SHA256
Get-FileHash .\my-other-file.html -algorithm SHA256
```

`grep (pipe results to grep)`
```powershell
# find errors, excluding warnings, after build
dotnet build | Select-String "error" | Select-String -Pattern "warning" -NotMatch
# default
dotnet build | Select-String "error"
# OR
dotnet build | Select-String "error|warning"
# Count
(dotnet build } Select-String "error").Count
# Show +/- 1 line from output for context
dotnet build | Select-String "error" -Context 1,1

# To search for file names (wildcard)
Get-ChildItem *.tsx
# And to pipe that result into a string-contents grep:
Get=Childitem *.tsx | Select-String "<button>"
```

`Measure Objects`
```C#
# Measure-Object
Get-Content "c:\your\file\path\example.tsx" | Measure-Object -Line
# Can pass args: -Line -Word -Character -Property
```

`See System ENV K/Vs`
```C#
Get-ItemProperty -Path "HKCU:\Environment"
```

`System Execution Policies (Windows)`
> https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.5#powershell-execution-policies
```C#
Get-ExecutionPolicy -List

# Update Execution Policy
Set-ExecutionPolicy -ExecutionPolicy <PolicyName> -Scope <scope>

# Set back to Undefined to "remove" execution policy (factory defaults all to Undefinend)
Set-ExecutionPolicy -ExecutionPolicy Undefined -Scope LocalMachine
```

`start ssh agent`
```powershell
Get-Service ssh-agent | Select StartType
Set-Service -Name ssh-agent -StartupType Manual
Start-Service ssh-agent
```

`run cmd prompt in pshell`
```C#
cmd  // starts cmd prompt in window
exit // returns to pshell in window
```

```
run "external commands" like .bat or .cmd, executables (.exe) or non-native cmdlets and command-line tools (like in your PATH or full pathed)... 
```
`&` call operator
```C#
& notepad.exe
& calc.exe

& "C:\Path\To\SomeExecutable.exe"
```

`run single cmd prompt command in pshell`
```C#
cmd /c <command>
// e.g.
cmd /c dir // like ls
cmd /c set # displays your system env
cmd /c set > file_name.txt // like cat
```

`list all running processes w/ binary program names`
```powershell
netstat -ba # will require elevated perm
netstat -ban # this will also show IPs
```

`get powershell version`
```powershell
$PSVersionTable.PSVersion
```

`open persistent PS profile file`
`will create new $PROFILE if not exists`
```powershell
code $PROFILE.AllUsersAllHosts
```

`put this inside your $PROFILE.ps1`
`opens specified dir on shell launch`
```powershell
Set-Location C:\Users\User\Dev
```

`to Set-Alias that takes params`
```powershell
function ListAll { # script block/fn
    Get-ChildItem -Force
}

Set-Alias ls-a ListAll # create Alias/invoke
# Set-Alias -Name list -Value cmdlet/fn
# this above syntax only works for no params
```

`create a symbolic link shortcut to path`
```powershell
New-Item -itemtype symboliclink -Path "PathWhereYouWantToPutShortcut" -name "NameOfShortcut" -value "PathOfWhatYourTryingToLinkTo"
```

`start transcript of entire session to local file`
```powershell
Start-Transcript
Stop-Transcript # stop when done
```

`find windows IPs`
```powershell
ipconfig
```

`find WSL IPs`
```powershell
wsl hostname -i
wsl hostname -I
```

`Rename directory (like bash mv)`
```powershell
Rename-Item "D:\temp\Test Test1"
```

`open Visual Studio IDE latest version`
```powershell
start devenv
```

`open Visual Studio IDE specific solution (folder or file)`
```powershell
start devenv solution1.sln # file extension? solution?
# because I have multiple VS installed on my machine, i need to include the entier absolute path to the executable in order to run from CLI
```

`open current folder in windows explorer`
```powershell
ii . # <<-- alias Invoke-item
```

`create a new file`
```powershell
New-Item example.txt
ni example.txt -type file
```

`append to file`
```powershell
"content to add" | add-content -path .\README.md
# OR
"content to add" >> .\README.md
```

`overwrite file contents`
```powershell
"overwrite stuff" > .\README.md
```

`string literals vs evaluation`
```powershell
'Hello $ man' # doesn't evaluate special characters or anything
"../blob/$Version" # $Version is evaluated as a variable expression
```

`delete recursive rm -rf`
```C#
Remove-Item -Recurse -Force <path>
```

`move item(s)`
```powershell
Move-Item -Path .\whatever\files -Destination .\destination -force
```

`copy item(s) -recurse if folder`
```powershell
Copy-Item -Path .\the\files -Recurse -Destination .\the\destination -force
```

`return the IP addr of the WSL (linux distro) VM`
```powershell
wsl hostname -I
```

# V. Command Prompt

`display directory contents`
```C#
dir // <<-- windows/cmd version of `ls`
```

`display system env`
```C#
set
```

`write env to file`
```C#
set > file_name.txt
```

`pipe to clipboard`
```C#
// ... | clip
where pip3 | clip
```

`initiate reboot ("windows terminal")`
```cmd
shutdown /r /t 0
(this might only work in windows terminal)
```

# VI. Oh My ZSH!

`runs zsh powerlvl10k setup (prompt styling)`
```sh
p10k configure
```

---
---
# :: FRAMEWORKS ::
---

# VII. Node

`find all running node processes`
```
ps -ef | grep node
```

`find node process by port`
```
lsof -i :3000
```

`kill process`
```
kill -9 PROCESS_ID
```
# VIII. .Net
`aspire CLI reference docs`
https://aspire.dev/reference/cli/commands/aspire/

`output running aspire details in JSON`
```C#
aspire ps --format Json
```

`clean and build`
```C#
// make sure to do this in the directory with the .sln file
dotnet clean
dotnet build --configuration Debug
```

`restore nuget packages`
```C#
dotnet restore
```

`run C# program.cs (entry point)`
```powershell
dotnet run
```

**(VSCODE)**

`generate assets for build and debug`
```C#
ctrl + shift + p // cmd pallette
// enter ".net: g"
// select ".NET: Generate Assets for Build and Debug"
```

`designate custom output/build directory`
```C#
URL: https://learn.microsoft.com/en-us/visualstudio/msbuild/customize-by-directory?view=visualstudio#directorybuildprops-example
```

**(EF)**
> https://learn.microsoft.com/en-us/ef/core/cli/dotnet

`project agruments`
```C#
// these default to the current directory
// the ARGS should be directories (not sln or csproj files and they don't need rel or abs paths, just the names)
// (esp. if you are in their housing dir)
--startup-project // where EF will build and run to find things like connection string
--project // where output files (migration and designer files) should go
```

`EF from the CLI`
```C#
// install, update, validate
dotnet tool install --global dotnet-ef
dotnet tool update --global dotnet-ef
dotnet ef
```

`Add-Migration`
```C#
dotnet ef migrations add
dotnet ef migrations add 0123456789_AddThing
```

`Update-Database`
```C#
// updates DB w/ latest migration (PMC: Update-Database)
dotnet ef database update
// or with a specific migration
dotnet ef database update 20180904195021_InitialCreate
// or specific DB (connection string)
dotnet ef database update 20180904195021_InitialCreate --connection your_connection_string
```

`create new console app .NET`
```powershell
dotnet new console -o ./CsharpProjects/TestProject
# pass `--use-program-main` for Program Class template
```

`push package to nuget.org`
```C#
dotnet nuget push <.\path\to\packed.1.0.0.nupkg> --api-key <abcdef12345> --source https://api.nuget.org/v3/index.json
```

`CSS Caching with ASP.NET`
```html
<!-- tick disable browser cache in browser dev tools... and/or... -->
<!-- in html markup (razor or w/e framework working w/ .NET)... -->
<link rel="stylesheet" href="~/css/site.css" asp-append-version="true">
<!-- asp-append-version="true" will append a new version ID to the css file that is compiled down... -->
 <!-- ...this ensures proper caching on changes to source -->
```

# IX. CSS
`copy css class declarations from web browser`
```css
/* When inspecting and adjusting CSS in browser dev tools... */
/* ...highlight all class declarations you made... */
/* ...right click and select "copy all declarations" */
```

---
---

# :: Operating System ::
---

# X. Linux
`pg up / pg down`
```sh
# if keyboard lacks specific keys
fn + up
fn + down
```

_Arch_
### `chezmoi` (like dotfiles stow)
`take current versions of my config files and sync them up to GH`
```sh
# still needs cd into chezmoi, git add, commit, push
chezmoi re-add

# optionally see what will be synced before hand...
chezmoi diff
```

`on a new machine, bootstrap my dotfiles`
```sh
chezmoi init --apply colinwilliams91

# pre-req steps:
New Omarchy machine
        │
        ▼
     install mise
        │
        ▼
   install chezmoi
        │
        ▼
chezmoi init --apply colinwilliams91
        │
        ├── ~/.config/git/config
        ├── ~/.config/gh-dash/config.yml
        └── ~/.config/mise/config.toml
```

`update a machine from the GH remote`
```sh
chezmoi update
```

`chezmoi helper cd to chezmoi master`
```sh
chezmoi cd
```

_WSL_

`reach into the WSL partition via path in file explorer`
```sh
# \\wsl.localhost\<distro>\home\<user>
\\wsl.localhost\Ubuntu\home\colin

# from inside partition, reach out on CLI via mnt/c/ or mnt/<drive>/
```

`basic WSL commands docs (including all DISTROs installs)`:
https://learn.microsoft.com/en-us/windows/wsl/basic-commands

`containerize existing project (.devcontainer) with Docker/WSL2 (good for deployment)`:
https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-containers#develop-in-remote-containers-using-vs-code

`check machine architecture`
```sh
uname -m
```

`check Ubuntu version`
```sh
lsb_release -a
```

`cross OS file access (wsl -> win)`
```sh
cd /mnt/c
```

`access linux files w/ win File Explorer`
```sh
# navigate to \\wsl.localhost\
```

`launch win files and programs from WSL`
```sh
# e.g.
powershell.exe /c start
```

`search for software to install` `<application>`
```sh
sudo apt search <audacity>
```
_install vGPU drivers to enable OpenGL rendering_: https://learn.microsoft.com/en-us/windows/wsl/tutorials/gui-apps#prerequisites

`install from cli`
```sh
sudo apt install audacity
sudo apt install nautilus # <- LINUX FILE EXPLORER GUI
```

`killall <-- terminates process`
```sh
killall <snap-store>
```

# XI. Windows
> Diagnostics Measuring Source Code (exmaples): docs/core/diagnostics/snippets/resource-monitoring
`determine machine architecture`
```cmd
echo %PROCESSOR_ARCHITECTURE%
```

`win quick assist (peer remote connection)`
```cmd
ctrl + win + q
# share code or enter code to connect
```

`view web page source code`
```powershell
# must have browser open and web page visible
ctrl + u
```

`invalidate windows hidden icon cache (db)`
```cmd
ie4uinit.exe -show
```

`find %UserProfile%`
```powershell
# access your home directory (which is typically your user profile, C:\Users\<UserName>
cd ~
# or you can open Windows File Explorer and enter %UserProfile% 
```

`.wslconfig`
```powershell
# documentation: https://learn.microsoft.com/en-us/windows/wsl/wsl-config#wslconfig
# actual contents of .wslconfig @ %UserProfile%
[wsl2]
processors=10
memory=2123366400
swap=1073741824
[experimental]
autoMemoryReclaim=gradual

# the WSL documentation suggests finding the GUI and configuring there:
# Start > WSL Settings

# the default is half of your RAM (reduce this further)
# I think the default is all of the processors (e.g. 20) (I reduced this to 10 or 5)

# blog with example .wslconfig
# https://www.valens.dev/blog/Take-control-of-your-WSL-resources-for-smooth-development
```

`turn on/off windows features`
```C#
Control Panel > Programs > Programs and Features > Turn Windows featrures on or off
```

`telnet "allows connecting to other computers remotely"`
```C#
// In "Turn Windows features on or off"
// ... check the Telnet box
[x] Telnet
```

`Use Telnet to check the port`
```powershell
telnet <address> <port_number>
telnet google.com 80
```

`dumbest windows shortcut ever`
`switch entire windows dekstop`
```C#
ctrl + win + right // next (new)
ctrl + win + left // prev (all old)
```

`inside file explorer:`
```C#
ctrl + l   // focus address bar
cmd        // enter cmd to open cmd in this location
powershell // open powershell in this location
```

`anywhere, but useful inside file explorer`
`more options include copy path, open powershell here, open linux shell here`
```C#
shift + right-click // opens menu with more options
```

---
---
# :: Databases ::
---
# XII. SQL
### MS SQL Server
> extremely good resource: https://www.mssqltips.com/

`CHECK IF AUTO_UPDATE_STATISTICS IS ON/OFF FOR DB`
```SQL
SELECT is_auto_create_stats_on, is_auto_update_stats_on
FROM sys.databases
WHERE name = 'YourDatabaseName';
```

`MANUALLY CREATE A SINGLE COLUMN STATISTIC`
```SQL
CREATE STATISTICS STATS_TableName_ColumnName ON [dbo].[TableName] (YourColumn);
```

`FIND ALL INDEXES IN TABLES (WITH INCLUDES COVERS)`
```SQL
SELECT 
    t.name AS TableName,
    i.name AS IndexName,
    i.type_desc AS IndexType,
    STRING_AGG(c.name + CASE WHEN ic.is_included_column = 1 THEN ' (INCLUDE)' ELSE '' END, ', ') AS Columns
FROM sys.tables t
JOIN sys.indexes i ON t.object_id = i.object_id
JOIN sys.index_columns ic ON i.object_id = ic.object_id AND i.index_id = ic.index_id
JOIN sys.columns c ON ic.object_id = c.object_id AND ic.column_id = c.column_id
WHERE t.name IN ('TableOne', 'TableTwo', 'TableThree', 'TableFour', 'TableFive', 'TableSix')
  AND i.type > 0  -- Exclude heaps
GROUP BY t.name, i.name, i.type_desc
ORDER BY t.name, i.name;
```

`CHECK STATISTICS FOR A COLUMN`
```SQL
DBCC SHOW_STATISTICS ("[db].[schema].[table]",YourColumn)
```

`CHECK CURRENT STATISTICS/INDEXES (age and activity)`
```SQL
SELECT 
    OBJECT_NAME(s.object_id) AS TableName,
    s.name AS StatName,
    sp.last_updated,
    sp.rows,
    sp.modification_counter
FROM sys.stats s
CROSS APPLY sys.dm_db_stats_properties(s.object_id, s.stats_id) sp
WHERE OBJECT_NAME(s.object_id) IN (
	  'YourTable'
	, 'YourTable2'
	, 'YourTable3'
	)
ORDER BY TableName, StatName;
```

`IDENTIFY WHICH COLUMNS INVOLVED IN QUERIES ARE MISSING STATISTICS`
```SQL
SET SHOWPLAN_ALL ON;
-- REMEMVER TO TURN IT OFF!

SET SHOWPLAN_ALL OFF;
-- ALL QUERY EXECUTION WILL BE DISABLED ON DB UNTIL YOU DO!
```

`FIND COLUMN in DB`
```SQL
SELECT * FROM information_schema.columns WHERE column_name = 'My_Column'
```

`SELF REFERENCING TABLE`
```SQL
SELECT a.something, b.other
FROM mytable a, mytable b
WHERE a.sometest val ...
AND b.othertest val...
```

`Find SQL Server Version T-SQL`
```SQL
SELECT @@VERSION
```

`Find Table Constraints`
```SQL
SELECT * FROM INFORMATION_SCHEMA.CONSTRAINT_COLUMN_USAGE
WHERE TABLE_NAME = 'Your_Table'
```

`Find Tables Indexes`
```SQL
SELECT
	OBJECT_SCHEMA_NAME(object_id) AS SchemaName,
	OBJECT_NAME(object_id) AS TableName,
	name AS IndexName,
	type_desc AS IndexType
FROM
	sys.indexes
WHERE
	OBJECT_SCHEMA_NAME(object_id) <> 'sys' -- Filter, this can be replaced with OBJECT_NAME(object_id) = 'Your_Table' to target one table
ORDER BY
	SchemaName, TableName, IndexName;
```

`WHEN to clean up CURSOR`
```SQL
IF CURSOR_STATUS('local', 'X') >= -1
BEGIN
    CLOSE X;
    DEALLOCATE X
END;
```

`list all schemas in DB`
```SQL
SELECT name FROM sys.schemas
-- dbo -> [dbo].table
-- lu  -> [lu].table
-- etc
```

`Find most recent backups on SQL Server Linux Instance`
```SQL
SELECT a.backup_set_id, a.server_name, a.database_name, a.name, a.user_name, a.position, a.software_major_version, a.backup_start_date, backup_finish_date, a.backup_size, a.recovery_model, b.physical_device_name
FROM msdb.dbo.backupset a join msdb.dbo.backupmediafamily b
	ON a.media_set_id = b.media_set_id
WHERE a.database_name = 'YOUR_DB'
ORDER BY a.backup_finish_date DESC
```

`Select * rows by distinct COLUMN (ROW_NUMBER() window function that will int++ each PARTITION`
```SQL
SELECT *
	FROM (
		SELECT *, -- select ALL and...
			ROW_NUMBER() OVER (PARTITION BY [ColForDistinct] ORDER BY [AnyCol]) AS ROW_NUMBER -- each partition will reset on next DISTINCT
		FROM [YourTable]
	) AS ROWS
WHERE ROW_NUMBER = 1 -- ensures only 1 per PARTITION
```

`Find COLUMN NAME LIKE whole DB` (search part of col)
```SQL
SELECT c.name AS 'ColumnName',
		(SCHEMA_NAME(t.schema_id) + '.' + t.name) AS 'TableName'
FROM sys.columns c
JOIN sys.tables t ON c.object_id = t.object_id
WHERE c.name LIKE '%Keyword%' -- your search keyword
ORDER BY TableName,
		ColumnName;
```

`Search ALL TABLEs, ALL COLUMNS for row that contains search_term`
```SQL
DECALRE @SearchTerm NVARCHAR(255) = 'your_search_term';
DECLARE @TableName NVARCHAR(255);
DECLARE @ColumnName NVARCHAR(255);
DECLARE @SQL NVARCHAR(MAX);

DECLARE TableCursor CURSOR FOR
SELECT TABLE_NAME, COLUMN_NAME
FROM INFORMATION_SCHEMA.COLUMNS
WHERE DATA_TYPE IN ('char', 'varchar', 'text', 'nchar', 'nvarchar', 'ntext');

OPEN TableCursor;
FETCH NEXT FROM TableCursor INTO @TableName, @ColumnName;

WHILE @@FETCH_STATUS = 0
BEGIN
	SET @SQL = 'IF EXISTS (SELECT 1 FROM ' + @TableName + 'WHERE ' + @ColumnName + ' LIKE ''%' + @SearchTerm + '%'') ' + 'PRINT ''' + @TableName + '.' + @ColumnName + '''';
	EXEC sp_executesql @SQL;

	FETCH NEXT FROM TableCursor INTO @TableName, @ColumnName;
END;

CLOSE TableCursor;
DEALLOCATE TableCursor;
```
### SSMS
`TURN ON "INCLUDE ACTUAL EXECUTION PLAN"`
```SQL
CTRL + M
```

`fix SSMS won't see new objects/tables`
```SQL
Edit > Intellisense > Refresh Local Cache
OR
ctrl + shift + r
```

`backup db (this stays on the SQL Server instance)`
```SQL
Object Explorer > Right click Database > Tasks > Back Up...
```

`make bacpac (movable dev copy) of db (can move to disk)`
```SQL
Object Explorer > Right click Database > Tasks > Export Data Tier Application
-- choose local drive
```
### ADS

`launch sql profiler`
```SQL
alt + p
-- OR right click on server and select Launch Profiler
-- SELECT session template (Azure SQL DB only has Standard_OnPrem option)
```

`stop/restart sql profiler`
```SQL
alt + s
-- THIS is a toggle, to restart press alt + s again
```

`open a saved XEL (profiler) file`
```SQL
ctrl + shift + p (cmd palette)
-- TYPE Profiler: Open XEL File, browse and select file
-- THIS will open file in the viewer
```

`output retrieves inserted values`
```SQL
INSERT INTO [MyTable] 
(Id, UserId, thingId, IsABool, ADateOrSomething)
OUTPUT INSERTED.UserId, INSERTED.thingId
VALUES (...); 
```

---
---
# :: Misc. ::
---

# XIII. Cron
**For Ubuntu/Debian, you can find `cron`logs at:**
```bash
/var/log/syslog
```

# XIV. Postman

`variables created/stored in "Environments" in postman can be passed into fields using {{}}`
```sh
Client ID: {{google_client_id}}
Client Secret: {{google_client_secret}}
```

```bash
grep nri // <--
```

`To get a list of all listening TCP ports using lsof`
```bash
sudo lsof -nP -iTCP -sTCP:LISTEN
```

`using ss tool (formerly netstat) to list all open ports`
```bash
ss -tulpn
```

#  XV. Tree

`tree [OPTIONS] [directory]` ("`.`" might not be necessary)
`List folder structure only directories from current directory`
```sh
tree -d .
```

`List folder structure only directors at depth 1`
```sh
tree -d -L 1 .
```
sudo apt install fonts-firacode
`List folder structure and all hidden files`
```sh
tree -a .
```

# XVI. Git
`WORKTREES: show which branches are on which WT`
```sh
git worktree list
# or show some metadata like "prunable"
git worktree list -v
```

`check staged files (in the git index) (meaning committed, working tree clean)`
```sh
# these are the files with changes (diffed against local disk of files)
git ls-files
```

`check a specific file in git history CLI`
```sh
# diff of your specific file only--latest commit where file actually changed
git log -p -1 -- <path/to/file>

# follows the file even if it was renamed or something dumb
git log -p -1 --follow -- <path/to/file>

# diffs the latest commit on the remote (specific file)
git show HEAD -- <path/to/file>

# pass the --word-diff flag to see word-based changes instead of the full lines (works for git log, git show, maybe more...)
```

`use git diff but with a specific commit instead of the staged index only)`
```sh
git diff <commit-hash>^!

# limit output to specific files
git diff <commit-hash>^! -- path/to/file
```

`how to omit specific files from git stage`
```sh
# :! operator inside quotes connected w/ the filename
# e.g.
git add -A -- . ':!myFile.ts'
```

`if you forked a repo from some boomer who uses SSH instead of HTTPS:`
```sh
git remote -v # see your remote stuff (you probably have an upstream or need one)
# if you see something like this:
# upstream        git@github.com:username/repo.git (fetch)
# then you are boomerized and using SSH, run this:
git remote set-url upstream https://github.com/username/repo.git
```

`show all changes from specific commit in terminal`
```bash
git show <commit-hash>
# to just see changed file names
git show --name-only <commit-hash>
```

`see the diff of a single file`
```sh
git diff -- path/to/file
```

`"cherry-pick" a commit from a different repo into target repo`
```bash
# Source - https://stackoverflow.com/a/9507417
# Posted by Robert Wahler, modified by community. See post 'Timeline' for change history
# Retrieved 2026-08-31, License - CC BY-SA 4.0

git --git-dir=..\repo-with-commit.git \
format-patch -k -1 --stdout <commit SHA> | \
git am -3 -k
```

`show all branches (local + remote)`
```bash
git branch -a   # all
git branch -r   # remote
git branch -av  # all-verbose
git branch -rv  # remote-verbose
```

`list git worktrees with their head`
```bash
git worktree list --porcelain
```

`add a new worktree on a new branch sourced from a specific branch`
```bash
# this sources from your LOCAL existing_branch NOT the one on the remote
git worktree add -b new_branch ./path_for_newbranch  existing_branch
```

`stash files including new files`
```bash
git stash -u
```

`recall specific commit from the stash`
```bash
# they finally got rid of the awkward @{n} syntax
git stash pop 1 # recalls the 2nd index of the stash
```

`stash only staged files`
```bash
git stash push --staged -m "Stash only staged changes"
```

`tagging commits, usually for release`
```bash
git tag -l # the -l (list) flag is opt
# lists all current tags
git tag v1.0.0 2261e84e
# tags a commit by sha
git tag v1.0.1
# tags your current commit
git tag -a v1.0.2 -m "annotate this tag"
# -a flag for annotate -m for message

git show v1.0.0
# this will show associated commit

git log --pretty=oneline
# shows all commits pretty

git push origin --tags
# this will push all tags that aren't already on the remote up
```

`classic git log includes time stamps`
```bash
git log
```

`see all your commits on target branch`
`this is good for branches which constantly merge others in`
```bash
git log your-branch --since="YYYY-MM-DD" --until="YYYY-MM-DD" --author="YourGit.AuthorName"
-- you can find your git author name by running git log
```

`reasonable git log: short hash, relative date, commit author, commit subject line`
```bash
git log --decorate --all --pretty=format:"%C(brightyellow)%h%C(reset) %C(cyan)%ar%C(reset) %C(brightmagenta)%an%C(reset) %s %C(auto)%d%C(reset)"
```

| Placeholder | Meaning                      |
| ----------- | ---------------------------- |
| `%h`        | Short hash                   |
| `%H`        | Full hash                    |
| `%an`       | Author name                  |
| `%ae`       | Author email                 |
| `%cn`       | Committer name               |
| `%ce`       | Committer email              |
| `%ad`       | Author date                  |
| `%ar`       | Relative date ("2 days ago") |
| `%s`        | Subject line                 |
| `%b`        | Commit body                  |


`using the git stash stack`
```sh
git stash # puts all workind dir changes on top of stash stack
git stash apply # brings back that level of the stack into working dir (un staged)
git stash pop # same as apply except "pops" that level off the stack (dropping it)
git stash drop # removes the top level of the stack
git stash list # shows the entire stack, the newest is always the lowest number

git stash -u # same as git stash --include-untracked
# will include more than just modified and staged
git stash --all # similar to -u ?

git stash --patch # stash hunk at a time
```

`show part of the stash stack as diff`
```sh
# n == arbitrary index
git stash show -p 'stash@{n}
```

`git status`
```sh
git status -s # short output
```

`if you have changes on your remote that you didn't mean to track:`
`add dir and/or files to .gitignore`
`then use this command to remove from the index (the actual location in <baseOfRepo>/.git/index which is your staging area)`
```bash
git rm --cached put/here/your/file.ext # for files
git rm --cached folder/\* # for directory of files
# append --dry-run # to see what will happen w/o executing
git push ... # to update removal and untrack to remote
```
`CAUTION: i have only used this on auto-generated files, so i safely know they will be recreated locally upon deletion...`
`proceed with caution by backing up files if this is not the case for you...`

`bring committed changes back to working directory (e.g. for committed files you want to stash that have not been pushed`
```bash
git reset HEAD~1 --soft
```

`probably best reset option. discard 2 of 3 git areas`
```bash
git reset --mixed
# discards commit and staged changes (in the git index) but KEEPS changes in your working dir (files in IDE)
```

`show remote repo branches state compared with local branches`
```bash
# git remote show <remote alias>
git remote show origin
```

`git add --patch "hunks"`
```bash
git add -p # shows hunks diff in CLI
```

`tool for giff from all commits on current branch`
```shell
gitk --all
```

`switch to FILE and discard changes (destructive)`
```bash
git restore
```

`move between branches (replaces checkout) doesn't discard changes`
```bash
git switch # only takes branch as arg
# checkout is for switching tags and commits
```

`source new branch from non-checked-out branch`
```bash
git checkout -b my-new-branch source-branch
```

#### Rebase
`how to proceed in interactive rebase`
```bash
# git rebase -i or something
# once you decide the strategy for rebasing (specific files squash, pick, reword, etc)
# then how to continue after handling merge conflicts and whatnot
git add README.txt && git rebase --continue
```
#### Read git files
`cat-file will decode git object blobs, binaries`
```sh
git cat-file < -e | -p > hash
# -e will emit zero status if object exists and non-zero if object is invalid
# -p will print decoded contents in pretty human readable format

git cat-file -t hash # prints the git object type
# e.g. "tree" or "commit"

git cat-file -s hash # prints the size of the git object
# e.g. 34
```

`how to get git objects to read`
```sh
git log --oneline
# d4d8373 (HEAD -> main, origin/main) commit msg
git cat-file -p d4d8373
# tree 75e196aa96922bb8077c3d3b92621696c109e76f
# author Colin Williams <colin.williams.dev@gmail.com> 1743921108 -0500
# committer Colin Williams <colin.williams.dev@gmail.com> 1743921108 -0500

# commit msg
git cat-file -p 75e196aa96922bb8077c3d3b92621696c109e76f
# 040000 tree a232127dbaf14b5532426c58551c092e9a1d347b    .github
# the hash i passed as the arg is the tree hash
# .github is the dir i made in this commit
# we can trace the a23212.. commit, and keep getting tree hashes until we get a "blob" hash which is the changed file
# cat-file that hash and we see the literal file contents at the time of the commit
# *bonus* no filename, path or metadata will exist in the blob, that data only exists in the tree object
# (that data is inferred by the location of the object which derrives its hash via SHA-1)

```
`check out parent commit only for specific file`
```sh
git checkout <commit-hash>^ -- <file-path>
# stages the "revision" diff
# basically like staging a cherry picked "revert"
# which you can test then decide to stage the revision (like an "undo")
# or toss away the staged revision, resuming current functionality
```

`get merge commits that had conflicts by date`
```sh
git log --merges --since="2024-06-01" --grep="^# Conflicts:" --pretty=oneline
```

# XVII. Agents
### Copilot
_the inline suggestion commands must be when the suggestions are visible_
`scroll through copilot inline suggestions`
```sh
alt + ]
alt + [
```

`open copilot inline suggestions in new tab`
```sh
ctrl + enter
```

`accept partial (next word) of inline suggestion`
```sh
ctrl + ->
```
#### Copilot slash-commands API quick reference
> https://github.blog/ai-and-ml/github-copilot/a-cheat-sheet-to-slash-commands-in-github-copilot-cli/#quick-reference
`Document sessions, async handoff, team sharing (GH gist or .md)`
```sh
/share [file|gist]
```

`reference IDE code selection in copilot CLI`
```sh
### the `#` symbol points at the selected code, which is already loaded in the context
gh copilot explain #
gh copilot tests # -> generates tests for selected code
gh copilot fix # -> fixes selected code
gh copilot suggest # → suggest improvements for the selected code.
gh copilot docs # → generate documentation for the selected code.
gh copilot refactor # → refactor the selected code.
```

`references in agent-native rules' file`
```sh
# Referencing anything with @ (prefix?) will prompt the agent to read during startup
```

> https://github.com/alirezarezvani/claude-code-skill-factory/blob/dev/documentation/templates/MASTER_SLASH_COMMANDS_PROMPT.md#2-bash-permission-patterns-critical
`anthropic official rule/api for agent slash-command creation: allowed bash commands`

#### Squad (`squad-cli`)
> _docs: https://bradygaster.github.io/squad-pr/guide/sample-prompts.html_

> _https://bradygaster.github.io/squad-pr/reference/cli.html_

| Command | Description | Requires .squad/ |
| ------- | ----------- | ---------------- |
| squad | Enter interactive shell (no args) | No |
| squad init | Initialize Squad in the current repo | No |
| squad init --global	| Create a personal squad at ~/.squad/ | No |
| squad init --mode remote <path>	| Initialize linked to a remote team root | No |
| squad shell	| Enter the interactive shell explicitly	| Yes |
| squad status	| Show which squad is active and why	| Yes |
| squad doctor	| Validate squad setup integrity (9-check diagnostic)	| Yes |
| squad hire	| Team creation wizard	| Yes |
| squad hire --name <name> --role <role>	| Add a specific member	| Yes |
| squad upgrade	| Upgrade Squad-owned files to latest version	| Yes |
| squad upgrade --migrate-directory	| Rename legacy directory to .squad/ | Yes |
| squad link <team-repo-path>	| Link project to a remote team root | Yes |
| squad export	| Export squad to a portable archive	| Yes |
| squad export --out <path>	| Export to a custom path	| Yes |
| squad import <file>	| Import a squad from an export archive | No |
| squad import <file> --force	| Replace existing squad (archives the old one) | No |
| squad triage	| Scan for work and categorize issues | Yes |
| squad triage --interval <min>	| Continuous triage (default: every 10 min) | Yes |
| squad loop	| Continuous work loop (Ralph mode)	| Yes |
| squad loop --filter <label>	| Filter work loop by label	| Yes |
| squad heartbeat	| Run Ralph’s triage cycle manually	| Yes |
| squad heartbeat --dry-run	| Preview what Ralph would do	| Yes |
| squad copilot	| Add the @copilot coding agent to the team | Yes |
| squad copilot --off	| Remove @copilot from the team	| Yes |
| squad copilot --auto-assign	| Enable auto-assignment for @copilot	| Yes |
| squad plugin marketplace add|list|browse	| Manage plugin marketplaces | Yes |
| squad upstream add <path-or-url>	| Inherit skills from another squad | Yes |
| squad aspire	| Launch Aspire dashboard for observability | No |
| squad aspire --docker	| Force Docker mode for Aspire | No |
| squad scrub-emails [directory]	| Remove emails from Squad state files | No |
| squad --version	| Print installed version | No |

`chrome-devtools CLI reference` (_controls UI interactions via CLI_) (_used by chrome-devtools MCP under the hood_)
https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/skills/chrome-devtools-cli/SKILL.md#command-usage

# XVIII. Diagrams
`sequence diagrams syntax (md)`
<pre>
```sequence
Alice->Bob: Hello Bob, how are you?
Note right of Bob: Bob thinks
Bob->Alice: I am good thanks!
Note left of Alice: Alice responds
Alice->Bob: Where have you been?
```
</pre>

# XIX. Package.json/npm
`bump package version via npm CLI`
```sh
# makes appropriate version bump in package.json
# and commits files
npm version patch
npm version minor
npm version major
```

`referencing package.json fields`
```sh
# (e.g. in a package.json script)
${process.env.npm_package_version}
# e.g.
// ...
"scripts": {
  "ready": "node -e \"console.log(`Extension version ${process.env.npm_package_version} is ready for publishing!`)\""
}
// ...
```

#### Npm Package Life Cycle Events
`API - how npm handles the package.json script field`
| Lifecycle Event & Package Script Property | Script Timing & Purpose |
| ----------------------------------------- | ----------------------- |
| prepublish: | this is run BEFORE the package is packed and published, it will also need to run on local npm install without any arguments. |
| prepare: | this is to run both BEFORE the package is packed and published, as well as on local npm install without any arguments. This is going to run AFTER prepublish, but will run BEFORE prepublishOnly. |
| prepublishOnly: | this will run BEFORE the package is prepared and packed, and ONLY on npm publish. |
| prepack: | this will run BEFORE a tarball is packed (on npm pack, npm publish, as well as when installing git dependencies) |
| postpack: | this is run AFTER the tarball has been generated and moved into its final destination. |
| publish, postpublish: | this is run AFTER the package is published. |
| preinstall: | this is run BEFORE the package is installed |
| install, postinstall: | This will run AFTER the package is installed. |
| preuninstall, uninstall: | this is run BEFORE the package is uninstalled. |
| postuninstall: | this will run AFTER the package is uninstalled. |
| preversion: | this will run BEFORE bumping the package version. |
| version: | this will run AFTER bumping the package version, but BEFORE commit. |
| postversion: | this will run AFTER bumping the package version, and AFTER commit. |
| pretest, test, posttest: | this is run by the npm test command. |
| prestop, stop, poststop: | this is run by the npm stop command. |
| prestart, start, poststart: | this is run by the npm start command. |
| prerestart, restart, postrestart: | this is run by the npm restart command. It should be noted that: npm restart runs the start and stop scripts if no restart script is provided. |
| preshrinkwrap, shrinkwrap, postshrinkwrap: | this is run by the npm shrinkwrap command. |

# XIX. Tooling Misc.
`ffmpeg: convert png (or other?) to ico massively more efficient than online converters`
```sh
 ffmpeg -i favicon-32.png favicon.ico
```

# XXI. Vim/NVim
`**daily drivers**`
```sh
space space # fuzzy-find any file in the current dir
space s g   # search all files using grep w/ a preview
space e     # toggle the file tree on/off
ctrl w w    # hop from the file tree to/from the editor
shift h     # move left between the open "buffers" (tabs)
shift l     # move right between the open tabs
space b d   # close a tab
space b o   # close all other tabs but the current
space g g   # launch LazyGit in a floating pane (cwd)
space g f   # launch LazyGit Git Log (current) File
space u w   # toggle soft wrap
```

`enter INSERT mode with a newline`
```sh
o
```

`enter INSERT mode`
```sh
i
```

`delete line (no INSERT mode)`
```sh
dd
```

`quitting`
```sh
# save and quit
:wq

# quit no-save
:q!
```

`duplicate line downwards`
```sh
# yank & paste
yyp
```

#### Herdr
`prefix (leader) key`
```sh
# just space in NORMAL mode
space
```

`enter copy mode (win term ctrl + shift + m)`
```sh
prefix + [
# or -> space + [

# inside copy mode:
## to search
/ or ?
## to navigate
h j k l
ctrl + u ctrl + d ctrl + b ctrl + f
## start selection
v or space
## to yank (copy)
y or enter

## to exit
esc
```

`leader + ... commands`
```sh
# cycle window focus
ctrl + w
ctrl + h # move to left window
ctrl + l # move to right window
# open to file explorer
space + e
# move to other buffer
space + `
```

---
