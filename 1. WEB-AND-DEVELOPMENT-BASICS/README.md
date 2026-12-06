# STAGE 1 - DAY 1 
**Stage 1** starts with computers, files, and programs.A computer receives input, processes information, and produces output. When you click a button, your click is input. The computer processes it, and a change on the screen is output.

Four parts help this happen:
Part |What it does| Example
|--|--|--|
|CPU — processor | Executes machine instructions, including calculations and decisions.| Calculates 2 + 3.|
|RAM — memory |Holds information that running programs are currently using. |Holds the webpage you have open.|
|Storage — SSD or hard drive| Keeps files after a program closes or the computer turns off. |Stores your photos and code files.|
|Operating system |Manages hardware, files, and running programs.| Windows on your computer.|


A program is software that performs tasks. Your browser, code editor, and Windows itself are examples of software.

When you open a program, the operating system loads the necessary code and data into memory and arranges for its instructions to execute.

Source code is the human-readable text developers write to describe what software should do. Saving source code creates or updates a file; running software makes something happen.

For example:
`2 + 3`
A JavaScript engine—the part of a browser responsible for executing JavaScript—can process this expression and calculate `5`. Modern engines use a combination of interpretation and compilation to execute code.

At the hardware level, the CPU executes machine instructions. Software such as a JavaScript engine connects the code we write to those instructions.

Webpagesintroduce another kind of code:
Technology|	What you describe
|--|--|
|HTML	|The content and structure: headings, paragraphs, buttons, and forms.|
|CSS	| The presentation: colors, spacing, sizes, and layout.|
|JavaScript|	The behavior: calculations, reactions to clicks, and changes to content.|

These have different jobs. HTML describes a document; JavaScript expresses programming logic.

Consider the first piece of your Learning Tracker:

```html
 <h1>My Learning Tracker</h1>

 <p>I am learning how the web works.</p>
```

Here is what each part means:
- `<h1>` starts a main heading.
- `My Learning Tracker` is its text content.
- `</h1> `ends that heading.
- `<p>` and `</p>` surround a paragraph.

The browser recognizes these tags because HTML defines their meaning.

**How does the browser turn that text into a page?**

Files are stored as bytes. A byte contains eight bits, and each bit has a value of `0` or `1`. A character encoding, such as UTF-8, defines how text is represented using bytes.

The browser reads those bytes, decodes the text, and processes the HTML. A simplified journey looks like this:

![](/1.%20WEB-AND-DEVELOPMENT-BASICS/assets/mermaid-diagram.png)

A `parser` is software that reads structured text and identifies its parts.

The **DOM**, short for **Document Object Model**, is the browser’s representation of the document in memory. For our example, it contains a heading and a paragraph.

The browser then determines their appearance and position, using its default styles and any CSS you provide. Finally, it draws the page. These steps are introduced in [MDN’s explanation of how browsers work.](https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/How_browsers_work)

This explains an important distinction: your HTML file is the saved description; the displayed page is the browser’s result of processing that description.

`QUESTION :` For this first lesson, practice explaining these three things in your own words:
1. What is the difference between RAM and storage?
2. What role does the browser play when opening an HTML file?
3. In the example above, which part tells the browser “this is a heading,” and which part supplies the heading’s content?

`ANSWER :` 
1. RAM temporarily holds code and data that running programs use. Storage keeps saved files after the program closes or the computer shuts down. 
2. The browser’s role: The HTML parser is a component inside the browser. It reads HTML and builds the DOM—the document’s structure in memory. Other browser components calculate the layout and draw the page.

The simplified sequence is:
```
HTML text → parser → DOM → layout → painting → visible page
```

3. The `<h1>` tag: it identifies a main heading. In this example:

``` 
<h1>`My Learning Tracker`</h1>
```

`<h1>` and `</h1>` describe the element; My Learning Tracker supplies its text content.

`QUESTION :`
Now we can connect this to another fundamental: where does the browser get the HTML?

`ANSWER :` 
It can read a file saved on your computer. For a website, it usually requests the document from a server.
- A client is software that requests something. Your browser acts as a client.
- A server is software that receives requests and sends responses. It often runs on another computer.

For a simple webpage, the journey is:
1. Your browser sends a request for the page.
2. The server sends a response containing HTML.
3. Your browser processes that HTML and displays the page.
HTTP is the protocol—the agreed rules—used for these web requests and responses. We’ll examine an actual request later. MDN explains this client–server relationship.

`QUESTION :`
Try this checkpoint: After a server sends HTML to your browser, what work must the browser still do before you can see the page?

`ANSWER :` 
* The simplified sequence is:
```
Read HTML → build DOM → calculate sizes and positions → paint the page
```

## URL
Now let’s understand how the browser knows which page to request.

A URL, short for Uniform Resource Locator, is an address for a resource. A resource could be a webpage, image, or file.
Consider:
``https://example.com/lessons``
Part	|Meaning
|--|--|
|``https://``	|Use HTTPS to communicate over an encrypted connection.|
|``example.com`` |	The domain name, a human-readable name identifying the website.|
|``/lessons``	|The path, identifying the resource being requested from that website.|

The browser uses the address to contact the server and request ``/lessons``. The server decides what response to return.

A path can be handled by application code; it does not have to match a physical folder on the server.

`QUESTION :`
Quick check: In https://example.com/tasks, which part identifi

`ANSWER :` 
* The domain name is example.com, and the requested path is /tasks.es the website, and which part identifies the requested resource?

## Domain name and HTTP request
Next, let’s understand how the browser finds the server.

A domain name is convenient for people. To connect over a network, computers use IP addresses. An IP address is a network address used to reach a destination.

DNS, short for Domain Name System, helps translate domain names into IP addresses. Think of looking up a contact’s name to find their phone number.

For our example, the simplified process is:
1. The browser reads https://example.com/tasks.
2. It obtains an IP address for example.com, using DNS or a previously saved lookup.
3. It establishes a secure connection to the server.
4. It sends an HTTP request for /tasks.
5. The server sends a response.
6. The browser processes that response—for example, displaying an HTML page.
Notice the two jobs: DNS helps find the network destination; the web server handles the requested path.

`QUESTION :`
Try applying that distinction: Which part would DNS look up—`example.com` or /tasks?

`ANSWER :` 
DNS looks up` example.com`.
Once the browser has connected to the server, they communicate using HTTP, short for Hypertext Transfer Protocol. A protocol defines rules for communication, including how messages are structured and what they mean.
HTTP has two central messages: a request and a response.

For your Learning Tracker, a request could contain:
Informatio|	Example	|Meaning
|--|--|--|
|Method	|GET	|Ask to retrieve a resource.|
|Path|	/tasks|	Identify the requested resource.|
|Host|	example.com|	Identify the website being contacted.|

The server is running software that reads this request and decides how to respond. For /tasks, your future application might load tasks from a database and generate a page.

The response contains:
- A status code, describing the outcome.
- Headers, providing information about the response, such as its content type.
- Often a body, containing the actual content, such as HTML.

Three common status codes are:
Code	|Meaning
|--|--|
200 OK|	The request succeeded.|
404 Not Found	|The requested resource could not be found.
500 Internal Server Error	|An unexpected server problem prevented it from fulfilling the request.

If the response body contains HTML, the browser processes that HTML into the visible page. With HTTPS, the HTTP messages are encrypted while traveling between the browser and server.

You can now trace the whole journey:

URL → DNS lookup → connection → HTTP request → server processing → HTTP response → browser displays the 

`QUESTION :`
Understanding check: If your browser receives a 404 response, did it reach a server? Explain why.

`ANSWER :` 
A 404 means the browser did reach a server.
These are two separate steps:
1. Find and contact the server for example.com.
2. Ask that server for a resource, such as /tasks.

For a 404, the conversation is:
```
Browser → Server: “Please give me /tasks.”
```
Server → Browser: “404 — I cannot find that resource.”

The server must receive the request to send that response.

Compare:
Situation|	What happens
|--|--|
DNS lookup fails	|The browser cannot find the network address and normally shows a DNS error.
Server responds with 404	|Communication worked, but the requested resource was not found.
Server responds with 200|	Communication worked, and the request succeeded.

`QUESTION :`
A server returns 200 for /about and 404 for /tasks. Is the whole server unreachable, or is /tasks the missing resource?
`ANSWER :` 
`/tasks` is the missing resource. The server received the request and returned 404.

## Dev tool
`QUESTION :`
Now let’s observe a real request.

Your browser includes Developer Tools, usually called DevTools. These tools let you inspect what the browser receives and how it processes a webpage. The Network panel records requests and responses.

In Chrome on Windows:
1. Open Example Domain.
2. Press Ctrl + Shift + J to open DevTools.
3. Select the Network tab.
4. Press Ctrl + R to reload the page. Reloading creates requests for the panel to record.
5. Click the request whose Type is document—this is the main webpage.
6. In its Headers tab, find:
   - Request URL: the address requested.
   - Request Method: the action requested, such as GET.
   - Status Code: the outcome reported by the server.
7. Open the Response tab to see the HTML returned by the server.
These inspection steps follow the official Chrome DevTools guide.

The connection to our lesson is: the Response tab shows the HTML the browser receives; the webpage shows what the browser produces from it.

Send me your observations:
>Request URL:
Request Method:
Status Code:
One HTML tag you recognize in the Response:

`ANSWER :` 
Send me your observations:
>Request URL: https://example.com/
Request Method:GET
Status Code:304 Not Modified
One HTML tag you recognize in the Response:`<p>`

`GET` requests the page, and `<p>` identifies a paragraph.

The `304 Not Modified` response introduces a new concept: caching.

## Cache
A cache is a saved copy of data kept so it can be reused. Your browser can save a webpage’s HTML rather than download the same content repeatedly.

>Your request roughly means:
Browser: “I already have a copy. Has it changed?”
Server:  “304 Not Modified—reuse your copy.”
Browser: Uses the saved HTML to display the page.

Compare these responses to a GET request:
Status|	What happens
|--|--|
200 OK	|The response provides the requested content.
304 Not Modified|	The browser reuses its existing copy; the server does not resend the content.

`QUESTION :`
Now try a small experiment:
1. Keep DevTools open on the Network tab.
2. Check Disable cache near the top.
3. Reload the page.
4. Select the new document request and inspect its status and Response tab.
This checkbox disables the browser cache for the experiment. [Chrome’s documentation describes it here.](https://developer.chrome.com/docs/devtools/network/reference/#disable-cache)

Tell me the new status code and whether you can see HTML in the Response tab. Afterward, uncheck Disable cache.

`ANSWER :` 
200 OK is the expected result. The request succeeded. You’ve now observed both a successful response and cache validation with 304.

## DOM 

Next, let’s explore the DOM—Document Object Model more closely.

The browser parses HTML into a structure of objects in memory. Those objects represent elements such as headings and paragraphs. The browser uses that structure to display the page.

Two DevTools panels show different things:
Panel	|What it shows
--|--
Network → Response	|The HTML returned for the request.
Elements	|The browser’s current DOM, which can change after loading.

`QUESTION :`
Try changing the DOM yourself:
1. On the Example Domain page, right-click the Example Domain heading.
2. Select **Inspect**. DevTools should highlight its `<h1>` element.
3. In **Elements**, double-click the text between `<h1>` and `</h1>`.
4. Replace it with` My Learning Tracker`, then press Enter.
5. Look at the heading on the webpage.
This edits the browser’s DOM and immediately changes the displayed content. [Chrome documents this editing process here.](https://developer.chrome.com/docs/devtools/dom/#edit-content)

Before reloading, predict whether your change will survive. Then reload and tell me what happens.

`ANSWER :` 
the heading (`<h1>`) changed because you edited the browser’s DOM, and the browser updated the display.

Now finish the experiment: press Ctrl + R to reload the page.

`QUESTION :`
After reloading, does the heading:
- Keep the text you wrote?
- Return to Example Domain?

This tests whether your edit changed only the browser’s current page or also the HTML saved on the server.
`ANSWER :` 
our edit changed the browser’s DOM, while the server’s HTML stayed unchanged. Reloading rebuilt the DOM from the original HTML—either downloaded again or reused from cache.

To make a change persist, you need to edit and save the source file.

# EXCERISE
EXERCISE 1: [Create a first page](./EXERCISE.md) 
`QUESTION :` Tell me whether your paragraph change survives a reload this time.
`ANSWER :` 
Yes—saving the source file made your change persist.

The sequence was:

```
Edit text → save the file to storage → reload → browser reads the file and rebuilds the DOM
```

Your earlier DevTools edit changed only the current DOM. Your editor changed the saved HTML that the browser uses to build it.

Now let’s connect this to **where the page comes from**. The beginning of a URL—the scheme—tells the browser how to access a resource.
URL begins with|	How the browser gets the main document
--|--
file://	|Reads a file directly from your computer.
http:// or https://|	Requests it from a web server. That server can run on your computer or another computer.


In both cases, the browser can parse the HTML, build the DOM, calculate layout, and paint the page.

`QUESTION :`  Look at your Learning Tracker’s address bar. Does the address begin with file://, http://, or https://?

`ANSWER :` `file://` means the browser reads your HTML directly from your computer. It does not need a web server to retrieve that file.

# DAY 2
## Shell

Our next Stage 1 skill is using commands to work with files and folders.
Term	|Meaning
|--|--|
Terminal|	An interface where you type commands and see results.
Shell|	A program that understands and runs those commands.
PowerShell|	The shell we’ll use on Windows. It also supports writing scripts to automate tasks.

Microsoft introduces PowerShell as a command-line shell and scripting language in its [official overview.](https://learn.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7.6)

When you enter a command, the simplified process is:

```
You type → PowerShell parses the command → runs the requested operation → displays the result
```

Let’s start with: 
`Get-Location`

This displays your current working location. When working with files, that means the folder PowerShell is currently working in. [Get-Location documentation.](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-location?view=powershell-7.6)


Try it:
1. Press the Windows key, type PowerShell, and open it.
2. Type Get-Location.
3. Press Enter.
You should see a heading called Path, followed by a folder path.

Let’s navigate to your project folder. Enter:

```
Set-Location -LiteralPath 'D:\LE TUNG\LEARNING'
```

Here’s how PowerShell reads that command:
Part	|Meaning
|--|--|
Set-Location	|Change the current working location.
-LiteralPath	|A parameter specifying an exact path.
'D:\LE TUNG\LEARNING'	|The parameter’s value: your project folder. Quotes keep the path together because it contains spaces.

Changing the working folder gives later file commands a starting location.

Now check it: `Get-Location` 

Then enter: `Get-ChildItem`

This lists the files and folders inside your current folder. Here, child items means the items contained directly inside it.

# Understand file paths 

Next, let’s understand file paths and read your HTML through PowerShell.

An absolute path gives the full location:  `D:\LE TUNG\LEARNING\index.html`

A relative path starts from your current working folder. From inside your project folder, the same file can be addressed as: `.\index.html`

Here, `.` means the current folder, and `\` separates parts of the path.

Run :
 ```
Get-Content -LiteralPath '.\index.html' -Encoding UTF8
```

How PowerShell interprets it:
- Get-Content reads a file’s contents.
- -LiteralPath '.\index.html' identifies the file.
- -Encoding UTF8 specifies how to decode its bytes into text.
You should see your HTML source, including tags such as `<h1>`.

Notice that the same file can be processed differently by different programs:
Program	 | What it does with your HTML
|--|--|
PowerShell’s| Get-Content command	Reads and outputs the source text.
Browser	| Parses the HTML into a DOM and renders the page.

`QUESTION :` Run the command, then explain in one sentence why PowerShell shows the tags while the browser shows a heading.

`ANSWER :` `Get-Content` **decodes the file into text**, while the browser also parses the HTML, builds the DOM, calculates layout, and paints the page.

## Git
Next, we’ll introduce **Git**.

Git is a **version control tool** : software that records versions of your project so you can compare changes and recover earlier work.

Imagine changing your Learning Tracker’s heading today, then deciding tomorrow that the previous wording was better. Saving the file preserves its current contents. Git lets you deliberately record earlier versions as well.

Its basic workflow has three parts:
Part |	Purpose
|--|--|
Working tree|	The project files you edit.
Staging area|	Records the exact file versions selected for the next snapshot.
Commit	|Records that snapshot in your project’s history, along with information such as a message.

`Edit files → stage selected versions → commit a snapshot`

In an ordinary local repository, Git stores its database and history in a directory named `.git`. These operations work locally without an internet connection. [The official Git book explains this model.](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)

First, check whether Git is available. In PowerShell, run:
`git --version`

Here, PowerShell finds and launches the **Git program**, passing `--version` as an argument. Git interprets that argument and reports its installed version. [Git command documentation.](https://git-scm.com/docs/git)

Now we’ll prepare to record the first version of your Learning Tracker.

A Git repository is the database containing a project’s recorded versions and related information. First, let’s check whether your project is already inside one.

With PowerShell still in `/YOURPATH`, run: `git status`

Here:
- `git` launches the Git program.
- `status` is a subcommand telling Git to report the project’s current state.
Inside a repository, it reports things such as files that are new, modified, or staged for a commit.

If it says: `fatal: not a git repository ...`

that means Git couldn’t find a repository in the current folder or its parent folders. Your HTML file is still there; we simply haven’t set up its Git history yet.

Run:

```
git init -b main '/YOURPATH'
```

Here’s what the arguments mean:
- `init` means *initialize*: create the repository’s supporting files.
- `-b main` names the initial **branch** `main`. A branch represents a line of development in your project’s history.
- **The quoted path** identifies the project folder.

Git creates a directory at:
`/YOURPATH` 

This directory holds Git’s database and tracking information. Your HTML remains in the project folder where you edit it.

Initializing a repository prepares it for recording versions; it does not create your first snapshot.

With PowerShell still in your project folder, run: `git status`

You should now see information such as:
Message	|Meaning
--|--
No commits yet|	No snapshots have been recorded.
Untracked files	|Git sees files that haven’t been selected for tracking yet.

``` 
>PS /YOURPATH> git status

On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        index.html

nothing added to commit but untracked files present (use "git add" to track)
 ```

Your repository is ready. Git sees your HTML file, but it is untracked.

Your current project folder is now: `/YOURPATH`

Run the next commands from that folder.

Let’s `stage` your HTML file—select its current contents for the first commit:

```
git add index.html
```
Git reads the file’s current contents and prepares that version for recording. If you edit the file afterward, you must run git add again to update the staged version.

Now inspect the result:
```
git status
```
The relevant section should look like:
```
Changes to be committed:
        new file:   index.html
```
Here,  `new file` means this will be Git’s first recorded version of the file.

**Staging prepares a snapshot; committing records it in history.** We’ve only prepared it so far.

```
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   index.html

```

Your HTML file is now staged. Git has prepared its current version, but No commits yet confirms that no snapshot has been recorded in history.

Let’s create your **first commit.**

A commit records the staged snapshot along with information such as an author, timestamp, and descriptive message. Git stores this record in its local database.
```
git commit -m "Create initial learning tracker page"
```
How Git reads this command:
Part	|Meaning
--|--
`commit`|	Record the staged snapshot in history.
`-m`	|Supply the commit message directly in the command.
`"Create initial learning tracker page"`|	The message describing what this snapshot introduces. Quotes keep it together as one argument.


A useful commit message describes what changed, so someone reading the history can understand the purpose.
```
PS /YOUPATH> git commit -m "Create initial learning tracker page"

[main (root-commit) b93eb26] Create initial learning tracker page
 1 file changed, 2 insertions(+)
 create mode 100644 index.html
```

Your first commit succeeded. Its short identifier is b93eb26.

Here’s what the output means:
Output|	Meaning
--|--
`main`	|The branch receiving the commit.
`root-commit`|	The first commit in this history; it has no preceding commit.
`b93eb26`	|A shortened identifier for this commit.
`1 file changed, 2 insertions(+)`	|The snapshot introduces one file containing two added text lines.
`create mode 100644`	|Git recorded a regular, non-executable file. Git file modes.

Now check whether any changes are still pending:
```
git status
```
If you haven’t edited anything else, it should report:
```
nothing to commit, working tree clean
```

**“Clean”** means Git sees no pending changes to report; it doesn’t assess whether your application works correctly.

Then inspect your recorded history:
```
git log --oneline
```

log reads the commit history. --oneline displays each commit compactly, with a short identifier and its message’s first line. [Git log documentation.](https://git-scm.com/docs/git-log)
```
b93eb26 (HEAD -> main) Create initial learning tracker page
```
In `(HEAD -> main)`, **HEAD** identifies your current checkout. Here, it follows the `main` branch, which points to commit `b93eb26`. [Git explains these pointers here.](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)

Now let’s inspect a change before staging it.
1. Open `[your HTML file]` in your editor.
2. Change the text inside your existing `<p>` element to describe your personal learning goal.
3. Save the file.
4. Keep this edit unstaged for now, then run:
>```
>git status
>git diff
>```

`git status` should report the file as modified.

`git diff` **compares your working files with the versions in the staging area**. Because the staging area currently matches your first commit, you’ll see your new edit compared with that recorded version. [Git diff documentation.](https://git-scm.com/docs/git-diff)

Within the change block:
- A line beginning with `-` shows the old content being removed.
- A line beginning with `+` shows the new content being added.

Saving a file updates your working copy. Staging and committing are separate steps that you control.

```

diff --git a/index.html b/index.html
index 8663f2f..a9aaa6e 100644
--- a/index.html
+++ b/index.html
@@ -1,2 +1,3 @@
 <h1>My first page</h1>
-<p>This is my first paragraph.</p>
\ No newline at end of file
+<p>This is my first paragraph.</p>
+<p>TO BE A REACTJS DEVELOPER</p>
```

Here’s how to read its main parts:
Output|	Meaning
--|--
`a/index.html` and `b/index.html`	|Labels for the old and new versions of the same file.
`8663f2f..a9aaa6e`|	Short identifiers for the old and new file contents.
`@@ -1,2 +1,3 @@`	|The displayed region starts at line 1: two lines in the old version, three in the new version.
`+<p>TO BE A REACTJS DEVELOPER</p>`|	Your newly added line.

The original paragraph appears with both - and + because the previous file had no final line break. Adding another paragraph introduced a line break after it, so Git reports that line as replaced even though its wording stayed the same.

Now stage the updated file: 
```
git add index.html
```
Then run these commands separately:
```
git diff
```
```
git diff --staged
```
They compare different things:
- `git diff `compares your working file with its staged version.
- `git diff --staged` compares the staged version with the latest commit.

```
PS /YOURPATH git diff
PS /YOURPATH git diff --staged
diff --git a/index.html b/index.html
index 8663f2f..dcb4786 100644
--- a/index.html
+++ b/index.html
@@ -1,2 +1,4 @@
 <h1>My first page</h1>
-<p>This is my first paragraph.</p>
\ No newline at end of file
+<p>This is my first paragraph.</p>
+<br>
+<p>TO BE A REACTJS DEVELOPER</p>
```
the results match the two comparisons:
Location	|Current contents
--|--
Working file|	Your updated four-line HTML.
Staging area|	The same updated version.
Latest commit, b93eb26|	The original two-line version.

Therefore:
- `git diff` is empty: the working file matches the staged version.
- `git diff --staged` shows changes: the staged version differs from the latest commit.
Your staged version now also includes `<br>`, an HTML element that tells the browser to insert a line break.

**The update is prepared, but it still needs a commit to enter the recorded history.**

Run these commands one at a time:
```
git commit -m "Add React developer learning goal"
```
```
git status
```
```
git log --oneline
```
The new commit will record your staged version and reference the first commit as its parent, connecting the two snapshots into a history.

Afterward, you should see a clean working tree and two commits in the log.

```
PS /YOURPATH> git commit -m "Add React developer learning goal"
[main 0621428] Add React developer learning goal
 1 file changed, 3 insertions(+), 1 deletion(-)
PS /YOURPATH> git status
On branch main
nothing to commit, working tree clean
PS /YOURPATH> git log --oneline
0621428 (HEAD -> main) Add React developer learning goal
b93eb26 Create initial learning tracker page
```

Your Git exercise is complete. You now have:
- `b93eb26`: your initial page.
- `0621428`: the updated page with your learning goal.
- A clean working tree: no pending changes reported by Git.
main now points to the new commit, while the first commit remains in the history.

One final Stage 1 understanding check. Imagine this sequence:
1. You change your paragraph to I want to learn React. and run git add index.html.
2. You change it again to I want to learn React and Next.js. and save the file.
3. You run git commit without running git add again.

**Staging captured that specific version of the file**. In this example, the later “React and Next.js” edit would remain in your working file as an unstaged change after the commit.