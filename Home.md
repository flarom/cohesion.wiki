![cohesion wiki banner](https://github.com/flarom/cohesion/blob/main/cohesion/wiki/wikibanner.png)

Cohesion is a free and open source Markdown text editor inspired by [Apostrophe](https://apps.gnome.org/en/Apostrophe/).

## Tutorial pages
- [Basic Markdown syntax](https://github.com/flarom/cohesion/wiki/Basic-Markdown-Syntax)  
Learn the basic syntax of markdown and the Cohesion flavored markdown

- [Document meta](https://github.com/flarom/cohesion/wiki/Document-meta)  
Learn how to use metadata on your documents to better organize your files

- [Scripting](https://github.com/flarom/cohesion/wiki/Scripting)  
Learn how to create scripts and automation inside of Cohesion documents

## Markdown Cheat Sheet
<table>
        <thead>
            <tr>
                <th>Element</th>
                <th>Markdown Syntax</th>
                <th>Rendered Output</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>Heading</td>
                <td>
                    <pre>
                        <code>
# H1
## H2
### H3
                        </code>
                    </pre>
                </td>
                <td>
                    <h1>H1</h1>
                    <h2>H2</h2>
                    <h3>H3</h3>
                </td>
            </tr>
            <tr>
                <td>Bold</td>
                <td><code>**Bold Text**</code></td>
                <td><strong>Bold Text</strong></td>
            </tr>
            <tr>
                <td>Italic</td>
                <td><code>*italicized text*</code></td>
                <td><em>italicized text</em></td>
            </tr>
            <tr>
                <td>Strikethrough</td>
                <td><code>~~Strikethrough text~~</code></td>
                <td><del>Strikethrough text</del></td>
            </tr>
            <tr>
                <td>Underlined</td>
                <td><code>__Underlined text__</code></td>
                <td><ins>Underlined text</ins></td>
            </tr>
            <tr>
                <td>Highlight</td>
                <td><code>==Highlighted text==</code></td>
                <td><mark>Highlighted text</mark></td>
            </tr>
            <tr>
                <td>Subscript</td>
                <td><code>H~2~O</code></td>
                <td>H<sub>2</sub>O</td>
            </tr>
            <tr>
                <td>Superscript</td>
                <td><code>X^2^</code></td>
                <td>X<sup>2</sup></td>
            </tr>
            <tr>
                <td>Blockquote</td>
                <td><code>> blockquote</code></td>
                <td>
                    <blockquote>
                        <p>blockquote</p>
                    </blockquote>
                </td>
            </tr>
            <tr>
                <td>Ordered List</td>
                <td>
                    <pre>
                        <code>
1. First item
2. Second item
3. Third item
                        </code>
                    </pre>
                </td>
                <td>
                    <ol>
                        <li>First item</li>
                        <li>Second item</li>
                        <li>Third item</li>
                    </ol>
                </td>
            </tr>
            <tr>
                <td>Unordened List</td>
                <td>
                    <pre>
                        <code>
- First item
- Second item
- Third item
                        </code>
                    </pre>
                </td>
                <td>
                    <ul>
                        <li>First item</li>
                        <li>Second item</li>
                        <li>Third item</li>
                    </ul>
                </td>
            </tr>
            <tr>
                <td>Task List</td>
                <td>
                    <pre>
                        <code>
- [x] Write the press release
- [ ] Update the website
- [ ] Contact the media 
                        </code>
                    </pre>
                </td>
                <td>
                    <ul>
                        <li style="list-style-type: none;"><input type="checkbox" disabled="" style="margin: 0px 0.35em 0.25em -1.6em; vertical-align: middle;" checked=""> Write the press release</li>
                        <li style="list-style-type: none;"><input type="checkbox" disabled="" style="margin: 0px 0.35em 0.25em -1.6em; vertical-align: middle;"> Update the website</li>
                        <li style="list-style-type: none;"><input type="checkbox" disabled="" style="margin: 0px 0.35em 0.25em -1.6em; vertical-align: middle;"> Contact the media </li>
                    </ul>
                </td>
            </tr>
            <tr>
                <td>Code</td>
                <td><code>`code`</code></td>
                <td><code>code</code></td>
            </tr>
            <tr>
                <td>Horizontal Rule</td>
                <td><code>***</code></td>
                <td>
                    <hr>
                </td>
            </tr>
            <tr>
                <td>Link</td>
                <td><code>[title](https://www.example.com)</code></td>
                <td><a href="https://www.example.com" target="_blank">title</a></td>
            </tr>
            <tr>
                <td>Image/Multimidea</td>
                <td><code>![alt text](image.png)</code></td>
                <td><img src="https://placewaifu.com/image/200" alt="alt text"></td>
            </tr>
            <tr>
                <td>Table</td>
                <td>
                    <pre>    
                        <code>
| Syntax    | Description |
| --------- | ----------- |
| Header    | Title       |
| Paragraph | Text        | 
                        </code>
                    </pre>
                </td>
                <td>
                    <table>
                        <thead>
                            <tr>
                                <th>Syntax</th>
                                <th>Description</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td>Header</td>
                                <td>Title</td>
                            </tr>
                            <tr>
                                <td>Paragraph</td>
                                <td>Text</td>
                            </tr>
                        </tbody>
                    </table>
                </td>
            </tr>
            <tr>
                <td>Fenced Code Block</td>
                <td>
                    <pre>
                        <code>
```
{
    "firstName": "John",
    "lastName": "Smith",
    "age": 25
}
``` 
                        </code>
                    </pre>
                </td>
                <td>
                    <pre>
                        <code>
{
    "firstName": "John",
    "lastName": "Smith",
    "age": 25
}
                        </code>
                    </pre>
                </td>
            </tr>
            <tr>
                <td>Definition List</td>
                <td>
                    <pre>
                        <code>
term
: definition
                        </code>
                    </pre>
                </td>
                <td><dl><dt>term</dt><dd>definition</dd></dl></td>
            </tr>
            <tr>
                <td>Abbreviation</td>
                <td>
                    <pre>
                        <code>
*[HTML]: Hypertext Markup Language
HTML
                        </code>
                    </pre>
                </td>
                <td><abbr title="Hypertext Markup Language">HTML</abbr></td>
            </tr>
            <tr>
                <td>Emoji</td>
                <td><code>:woozy_face:</code></td>
                <td>🥴</td>
            </tr>
        </tbody>
    </table>

## Used libraries and graphics
| **Libraries**                                                                                      |                    |
| :------------------------------------------------------------------------------------------------- | ------------------ |
| [CodeMirror](https://codemirror.net/)                                                              | Text editor field  |
| [Showdownjs](https://showdownjs.com/)                                                              | Markdown processor |
| [JSZip](https://stuk.github.io/jszip/)                                                             | Folder compressor  |
| [html2pdf.js](https://ekoopmans.github.io/html2pdf.js/)                                            | HTML to PDF parser |
| **Graphics**                                                                                       |                    |
| [Google Material Symbols & Icons](https://fonts.google.com/icons)                                  | Symbolic icons     |
| [Papirus icons](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme/)                     | Colored icons      |
| **General inspiration**                                                                            |                    |
| [GNOME Text Editor](https://apps.gnome.org/TextEditor/)                                            | Original app icon  |
| [Apostrophe](https://apps.gnome.org/Apostrophe/)                                                   | Layout and design  |
| [GNOME Human Interface Guidelines](https://developer.gnome.org/hig/)                               | Design language    |