# Overview
In order to create documentation that matches the quality and innovation of the code we must write well written text delivered with an innovative experience.  This experience will be driven by well structured markup which will allow us to 'compile' our documentation not only in HTML but also PDF, eBook and other mediums.

Our documentation markup is based on the new, and still evolving, [HTMLBook Spec](https://github.com/oreillymedia/HTMLBook)being drafted by O'Reilly Media. We have added a couple of custom attributes to add some unique features (e.g. tracking updates between versions) but for the most part we should try to stay as close to the spec as possible.

# Strategy
Instead of creating one or two large manuals, our 'documentation strategy' is to create numerous concise manuals for each major topic in Rock.  For example we would have a separate manuals for each of the following:
* Installation
* Administrative Tasks
* Reporting
* Giving Features
* Check-in
* etc.

This is very similar to how MailChimp provides their [resource library](http://mailchimp.com/resources/).

# The Structure of a Book
To help build an innovative reading experience we have developed several tools to help us build the documents that will make up our documentation.  These tools will be used to assemble the documents and compile them for use in different mediums.

The actual markup will used to write each 'chapter' of the book. These chapters will be linked to the documents. Our code will then stitch the document together using the chapters creating a dynamic table of contents.

Each book will belong to a category (Installation, Daily Usage, Administration, Technical). They will also have several versions which will match to a specific version of Rock.

# Creating a Chapter

Below is the 'stub' markup for a simple chapter that has two sections.

```html
<section data-type="chapter" id="sample-chapter">
    <a name="sample-chapter" data-summary="this will be used to dyamically create a listing 
    of all deep links available in a book with a quick summary of what they link to. Will be 
    helpful for creating cross links"></a>
            
     <!-- Chapter Introduction
     Hopefully most chapters won't have introductions. Instead they should hop right in
     to explaining the topic at hand.  When needed though here it is. -->

     <h1>Welcome</h1>
     <p>
         Rock provides a wealth of tools when it comes to reporting.  Each is a balance
         of simplicity and power. We'll walk you through each tool quickly to give you
         a basic understanding of what's available and the job each is best suited to.
     </p>

     <!-- Sections are the primary unit of the chapter -->
     <section data-type="sect1">
         <h1>Section 1</h1>
         <p>Now is the time for all good men...</p>
     </section>

     <section data-type="sect1">
         <a name="sample-chapter_section-name" data-summary="summary..."></a>
         <h1>Section 2</h1>
         <p>Now is the time for all good women...</p>
     </section>
</section>
```

That's it, pretty simple, right?  Let's look at some additional items you can add to make your chapters a bit more rich.

## Sub-Sections
Yes, sections can have sub sections.  Before you add one though really think through if this is needed.  We should try to keep the documentation as concise and 'light' as possible.  If you must though here is the markup.

```html
<!-- First Level -->
<section data-type="sect1">
    <a name="sample-chapter_section-name" data-summary="summary..."></a>
    <h1>Section 1</h1>
    <p>Now is the time for all good men...</p>

    <!-- Second Level -->
    <section data-type="sect2">
        <h2>Sub Heading</h2>
        <p>I just had to have a sub-section..</p>

        <!-- Third Level -->
        <section data-type="sect3">
            <h3>Sub Sub Heading</h3>
            <p>Seriously, just because you can doesn't mean you should...</p>
        </section>

    </section>

</section>
```

Note that when you add sub sections (limited to five levels in HTMLBook) your heading tag should match the level.

```
"sect1" -> h1
"sect2" -> h2
"sect3" -> h3
"sect4" -> h4
"sect5" -> h5
```

## Common Elements
Feel free to add the following markup elements to your chapters. This is a subset of the items in the HTMLBook standard, but they should meet all of your needs.  If not feel free to check the [HTMLBook Spec](https://github.com/oreillymedia/HTMLBook/blob/master/specification.asciidoc). If you do feel like an element should be add please talk with the Spark Team so we can ensure the proper styling will be applied for each medium (HTML, PDF, etc.)

### Images / Figures
Use the markup below it insert images to your chapter.  Note the use of a versioned filepath.  This will allow the same figure to have a different image in across versions.  More on versions below.

```html
<figure>
    <figcaption>Here Are Your Tools</figcaption>
    <img src=">>/1/0/7/images/chart-of-tools.jpg" alt="Chart of available tools" />
                    
    <!-- link is:
         >> - will be substituted by code to the base path of where on the server the content lives
         1 - the document id
         0 - the major version
         7 - the minor version    -->
</figure>
```

### Table
This is just your standard HTML syntax.

```html
<table>
    <caption>Table Caption</caption>
    <thead>
        <tr>
            <th>First</th>
            <th>Middle Initial</th>
            <th>Last</th>
        </tr>
    </thead>
    <tbody>
        <tr>
             <td>Alfred</td>
             <td>E.</td>
             <td>Newman</td>
        </tr>
    </tbody>
</table>
```

### Notes / Call-outs
HTMLBook has both note and a warning element.  This seems a little limiting so we will use just the note element and add an additional data- attribute to specify a couple of different types of notes.  Is is a slight departure from the spec, but this will allow us to give a specific icon and possibly background colors to each of the note types.

```html
<div data-type="note" data-note-type="<tip, warning, note, remember, example, code, learn-more>">
    <h1>Helpful Info</h1>
    <p>Just a note...</p>
</div>
```

### Video
Video, why not!  The syntax below will allow us to show the video in mediums where it's easy and appropriate and have a fallback for those that are disconnected.

```html
<video id="asteroids_video" width="480" height="270" controls="controls" poster=">>/1/0/7/images/fallback_image.png">
    <source src="video/html5_asteroids.mp4" type="video/mp4" />
    <source src="video/html5_asteroids.ogg" type="video/ogg" />
    <em>
        Sorry, this video element is not supported in your
        reading system. View the video online at http://example.com.
    </em>
</video>
```
Notice the versioning in the poster element.

Note: The syntax on this one might need to change a bit.  We'll know more when we get to compiling our first PDF document with a video in it.  Cant' wait, can you?

### Data List
Yeah not much exciting here... but, it is supporting in styling.

```html
<dl>
    <dt>Definition List Title</dt>
    <dd>Definition List Data</dd>
</dl>
```

### Block Quote
Again nothing new.

```html
<blockquote data-type="epigraph">
     <p>When in the course of human events...</p>
     <p data-type="attribution">U.S. Declaration of Independence</p>
</blockquote>
```

### Code Example
Bet we'll have some of these... no?

```html
<div data-type="example">
    <h5>Hello World in Python</h5>
    <pre data-type="programlisting" data-code-language="<python, csharp, html, aspx>">print "Hello World"</pre>
</div>
```
Note: Again, this markup might have to change.
