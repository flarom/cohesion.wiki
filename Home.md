![cohesion wiki banner](https://github.com/flarom/cohesion/blob/main/cohesion/wiki/wikibanner.png)

<br>
<br>

> ## Cohesion <sub>*noun*</sub>
> *The state of elements sticking together to form a unified, meaningful whole.*

<br>
<br>

## Tutorial pages
- [**Basic Markdown syntax**](Basic-Markdown-Syntax)  
Learn the basic syntax of markdown and the Cohesion flavored markdown

- [**Extended Markdown syntax**](Extended-Markdown-Syntax)  
Learn more advanced markdown applications

- [**Document meta**](Document-meta)  
Learn how to use metadata on your documents to better organize your files

- [**Scripting**](Scripting)  
Learn how to create scripts and automation inside of Cohesion documents

- [**Commands**](Commands)  
Learn how to use commands to speed up your writing

- [**Charts and Graphs**](Charts-and-Graphs)  
Learn how to create vector based charts and graphs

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
                <td><a href="https://github.com/flarom/cohesion/wiki/Basic-Markdown-Syntax#headings">Heading</a></td>
                <td>
                    <pre>
<code>
# H1
## H2
### H3
</code></pre>
                </td>
                <td>
                    <h1>H1</h1>
                    <h2>H2</h2>
                    <h3>H3</h3>
                </td>
            </tr>
            <tr>
                <td><a href="https://github.com/flarom/cohesion/wiki/Basic-Markdown-Syntax#bold">Bold</a></td>
                <td><code>**Bold Text**</code></td>
                <td><strong>Bold Text</strong></td>
            </tr>
            <tr>
                <td><a href="https://github.com/flarom/cohesion/wiki/Basic-Markdown-Syntax#italic">Italic</a></td>
                <td><code>*italicized text*</code></td>
                <td><em>italicized text</em></td>
            </tr>
            <tr>
                <td><a href="https://github.com/flarom/cohesion/wiki/Extended-Markdown-Syntax#strikethrough">Strikethrough</a></td>
                <td><code>~~Strikethrough text~~</code></td>
                <td><del>Strikethrough text</del></td>
            </tr>
            <tr>
                <td><a href="https://github.com/flarom/cohesion/wiki/Extended-Markdown-Syntax#underline">Underlined</a></td>
                <td><code>__Underlined text__</code></td>
                <td><ins>Underlined text</ins></td>
            </tr>
            <tr>
                <td><a href="https://github.com/flarom/cohesion/wiki/Extended-Markdown-Syntax#highlight">Highlight</a></td>
                <td><code>==Highlighted text==</code></td>
                <td><mark>Highlighted text</mark></td>
            </tr>
            <tr>
                <td><a href="https://github.com/flarom/cohesion/wiki/Extended-Markdown-Syntax#subscript">Subscript</a></td>
                <td><code>H~2~O</code></td>
                <td>H<sub>2</sub>O</td>
            </tr>
            <tr>
                <td><a href="https://github.com/flarom/cohesion/wiki/Extended-Markdown-Syntax#superscript">Superscript</a></td>
                <td><code>X^2^</code></td>
                <td>X<sup>2</sup></td>
            </tr>
            <tr>
                <td><a href="https://github.com/flarom/cohesion/wiki/Basic-Markdown-Syntax#blockquotes">Blockquote</a></td>
                <td><code>> blockquote</code></td>
                <td>
                    <blockquote>
                        <p>blockquote</p>
                    </blockquote>
                </td>
            </tr>
            <tr>
                <td><a href="https://github.com/flarom/cohesion/wiki/Basic-Markdown-Syntax#admonitions">Admonition</a></td>
                <td>
                    <pre>
<code>
> [!Warning]
> Do not push the big red button.
</code></pre>
                </td>
                <td>
                    <div>Warning<p>Do not push the big red button.</p></div>
                </td>
            </tr>
            <tr>
                <td><a href="https://github.com/flarom/cohesion/wiki/Basic-Markdown-Syntax#ordered-lists">Ordered List</a></td>
                <td>
                    <pre>
<code>
1. First item
2. Second item
3. Third item
</code></pre>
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
                <td><a href="https://github.com/flarom/cohesion/wiki/Basic-Markdown-Syntax#unordered-lists">Unordened List</a></td>
                <td>
                    <pre>
<code>
- First item
- Second item
- Third item
</code></pre>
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
                <td><a href="https://github.com/flarom/cohesion/wiki/Extended-Markdown-Syntax#task-lists">Task List</a></td>
                <td>
                    <pre>
<code>
- [x] Write the press release
- [ ] Update the website
- [ ] Contact the media 
</code></pre>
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
                <td><a href="https://github.com/flarom/cohesion/wiki/Basic-Markdown-Syntax#code">Code</a></td>
                <td><code>`code`</code></td>
                <td><code>code</code></td>
            </tr>
            <tr>
                <td><a href="https://github.com/flarom/cohesion/wiki/Basic-Markdown-Syntax#horizontal-rules">Horizontal Rule</a></td>
                <td><code>***</code></td>
                <td>
                    <hr>
                </td>
            </tr>
            <tr>
                <td><a href="https://github.com/flarom/cohesion/wiki/Basic-Markdown-Syntax#links">Link</a></td>
                <td><code>[title](https://www.example.com)</code></td>
                <td><a href="https://www.example.com" target="_blank">title</a></td>
            </tr>
            <tr>
                <td><a href="https://github.com/flarom/cohesion/wiki/Basic-Markdown-Syntax#imagesmultimidea">Image/Multimidea</a></td>
                <td><code>![alt text](image.png)</code></td>
                <td><img width="200" height="200" alt="128" src="https://github.com/user-attachments/assets/cfed6f92-493e-474c-8c5c-6d9921927f62" /></td>
            </tr>
            <tr>
                <td><a href="https://github.com/flarom/cohesion/wiki/Extended-Markdown-Syntax#tables">Table</a></td>
                <td>
                    <pre>    
<code>
| Syntax    | Description |
| --------- | ----------- |
| Header    | Title       |
| Paragraph | Text        | 
</code></pre>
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
                <td><a href="https://github.com/flarom/cohesion/wiki/Extended-Markdown-Syntax#fenced-code-blocks">Fenced Code Block</a></td>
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
</code></pre>
                </td>
                <td>
                    <pre>
<code>
{
    "firstName": "John",
    "lastName": "Smith",
    "age": 25
}
</code></pre>
                </td>
            </tr>
            <tr>
            	<td><a href="https://github.com/flarom/cohesion/wiki/Extended-Markdown-Syntax#expandable-sections-details">Details</a></td>
                <td>
                	<pre>
<code>
> [!DETAILS:Your title here]
> Your hidden content goes here.
</code></pre> 
                </td>
                <td>
                	<details>
                    	<summary>Your title here</summary>
                        <p>Your hidden content goes here.</p>
                    </details>
                </td>
            </tr>
            <tr>
                <td><a href="https://github.com/flarom/cohesion/wiki/Extended-Markdown-Syntax#definition-lists">Definition List</a></td>
                <td>
                    <pre>
<code>
term
: definition
</code></pre>
                </td>
                <td><dl><dt>term</dt><dd>definition</dd></dl></td>
            </tr>
            <tr>
                <td><a href="https://github.com/flarom/cohesion/wiki/Extended-Markdown-Syntax#abbreviation">Abbreviation</a></td>
                <td>
                    <pre>
<code>
*[HTML]: Hypertext Markup Language
HTML
</code></pre>
                </td>
                <td><abbr title="Hypertext Markup Language">HTML</abbr></td>
            </tr>
            <tr>
				<td><a href="https://github.com/flarom/cohesion/wiki/Extended-Markdown-Syntax#footnotes">Footnote</a>
                <td>
                	<pre>
<code>
Some word or something that needs explaining[^1].
 
[^1]: The explanation.
</code></pre>
                </td>
                <td>
                    <p>Some word or something that needs explaining<a id="fnref-1" href="#fn-1"><sup>[1]</sup></a>.</p>
                    <p><a id="fn-1" href="#fnref-1"><sup>[1]</sup></a>: The explanation.</p>
                </td>
            </tr>
            <tr>
                <td><a href="https://github.com/flarom/cohesion/wiki/Extended-Markdown-Syntax#ruby-text">Ruby Text</a></td>
                <td>
                    <pre>
<code>
[漢字]^(kan ji)
</code></pre>
                </td>
                <td>
                    <ruby> 漢<rp>（</rp><rt>kan</rt><rp>）</rp> 字<rp>（</rp><rt>ji</rt><rp>）</rp> </ruby>
                </td>
            </tr>
            <tr>
                <td><a href="https://github.com/flarom/cohesion/wiki/Extended-Markdown-Syntax#emoji">Emoji</a></td>
                <td><code>:woozy_face:</code></td>
                <td>🥴</td>
            </tr>
            <tr>
                <td>Fine Print</td>
                <td><code>-# Tiny title</code></td>
                <td><small>Tiny title</small></td>
            </tr>
            <tr>
                <td>Comments</td>
                <td><code>&lt;!-- Comment --&gt;</code></td>
                <td><!-- Comment --></td>
            </tr>
        </tbody>
    </table>

## Used libraries and graphics
| **Libraries**                                                                                      |                     |
| :------------------------------------------------------------------------------------------------- | ------------------- |
| [CodeMirror](https://codemirror.net/)                                                              | Text editor field   |
| [Showdownjs](https://showdownjs.com/)                                                              | Markdown processor  |
| [JSZip](https://stuk.github.io/jszip/)                                                             | Folder compressor   |
| [html2pdf.js](https://ekoopmans.github.io/html2pdf.js/)                                            | HTML to PDF parser  |
| [highlight.js](https://highlightjs.org/)                                                           | Syntax highlighting |
| **Graphics**                                                                                       |                     |
| [Google Material Symbols & Icons](https://fonts.google.com/icons)                                  | Symbolic icons      |
| [Papirus icons](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme/)                     | Colored icons       |
| **General inspiration**                                                                            |                     |
| [GNOME Text Editor](https://apps.gnome.org/TextEditor/)                                            | Original app icon   |
| [Apostrophe](https://apps.gnome.org/Apostrophe/)                                                   | Layout and design   |
| [GNOME Human Interface Guidelines](https://developer.gnome.org/hig/)                               | Design language     |