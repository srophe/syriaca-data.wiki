<div xmlns="http://www.w3.org/1999/xhtml" xmlns:xi="http://www.w3.org/2001/XInclude" data-template="templates:surround" data-template-with="templates/page.html" data-template-at="content">
    <xi:include href="../banner.html"/>
    <div class="container">
    <div class="row">
        <div class="col-md-8">
<p>Syriaca.org uses <a href="http://www.w3schools.com/css/css3_fonts.asp">CSS3 Web Fonts</a> to display Syriac fonts. This allows users to view the correct Syriac fonts
when viewing Syriaca.org content, without requiring any font installations. 
</p>
<p>If you would like to work with Syriaca.org content offline it may still be necessary to install Syriac fonts. 
Please follow the steps below to install fonts locally. </p>
<!--
            <p>If you cannot see Syriac text below, your device is not displaying Syriac properly:</p>
            <div class="well well-small">
                <p>
                    <bdi dir="ltr" lang="en" xml:lang="en">Test:</bdi>
                    <bdi dir="rtl" lang="syr" xml:lang="syr">ܫܠܡܐ</bdi>
                </p>
            </div>
            <p>This problem is commonly due to one of the following causes:</p>
            <ul>
                <li>incompatible web browser</li>
                <li>lack of <a href="http://www.unicode.org/standard/WhatIsUnicode.html">unicode</a> fonts</li>
                <li>incompatible operating system</li>
            </ul>
-->
            <h2>Recommended Web Browsers</h2>
            <p>
                Syriaca.org is best viewed using either the <a href="http://www.mozilla.org/en-US/firefox/new/">Firefox</a> or 
                <a href="https://www.google.com/intl/en/chrome/browser/">Chrome</a> browsers. Please try Syriaca.org in one of these recommended browsers to see if your problem persists before proceeding to the solutions below.                
            </p>
            <h2>Installing Fonts and OS Compatibility</h2>
            <dl>
                <dt>Mac OS</dt>
                <dd>Common Solution: Install <a href="http://www.bethmardutho.org/index.php/resources/fonts.html">fonts</a>
                </dd>
                <dd>If you cannot view Syriac characters you likely need to install a unicode Syriac font 
                    (the Mac OS does not come with any Syriac fonts). Syriaca.org recommends you install the 
                    Meltho family of Fonts available free from <a href="http://www.bethmardutho.org/index.php/resources/fonts.html">Beth Mardutho</a>. 
                    We recommend you install at least Estrangelo Edessa, though you may wish to install all the fonts.</dd>
                <dd class="well well-small">
                    <p>Note: Mac users may get an installation error because the Meltho fonts were originally designed for Windows. Please follow this protocol:</p>
                    <ol>
                        <li>Open each individual font icon in the Meltho Folder.</li>
                        <li>Once the "Font Book" window opens, select "Install Font."</li>
                        <li>A message will display, "Problems may have been found with some fonts during validation. Please review the reported problem before continuing…. One minor problem was found. Proceed with caution."
                        </li>
                        <li>Check the box "Select all fonts."</li>
                        <li>Select "Install checked."</li>
                    </ol>
                    <p>Even with Meltho or other fonts installed there is also a known conflict with Apple's default rendering of the ܘ (waw) character when a conflicting Arabic font is installed.</p>
                </dd>
                <dt>Windows</dt>
                <dd>Common Solution: Install <a href="http://www.bethmardutho.org/index.php/resources/fonts.html">fonts</a>
                </dd>
                <dd>Most versions of Windows come with Estrangelo Edessa preinstalled. If you would like to see Syriac text in other scripts (Serto or East Syriac), we recommend you install the Meltho family of Fonts available free from <a href="http://www.bethmardutho.org/index.php/resources/fonts.html">Beth Mardutho</a>.</dd>
                <dt>Mobile (iOS and Android)</dt>
                <dd>Common Solution: At this time users are reporting that our CSS allows Syriac text to display correctly on mobile devices. Please contact us using the feedback link below if this is not the case for you.</dd>
                <dt>Linux</dt>
                <dd>Common Solution: Install <a href="http://www.bethmardutho.org/index.php/resources/fonts.html">fonts</a>
                </dd>
                <dd>Syriac can be supported on some distributions of the Linux operating system. If you cannot view Syriac characters you likely need to install a unicode Syriac font. Syriaca.org recommends you install the Meltho family of Fonts available free from <a href="http://www.bethmardutho.org/index.php/resources/fonts.html">Beth Mardutho</a>. Notes: We recommend you install at least Estrangelo Edessa, though you may wish to install all the fonts.</dd>
<dt>oXygen XML Editor</dt>
                <dd>All of the underlying TEI data from Syriaca.org can be downloaded as raw XML files and viewed in an XML editor. The following guidelines explain how to configure one application, the <a href="https://www.oxygenxml.com/">oXygen XML Editor</a>, to display Syriac. These guidelines assume that one has already installed the Meltho family of fonts from <a href="http://www.bethmardutho.org/index.php/resources/fonts.html">Beth Mardutho</a> as described above.</dd>
<dd>The standard release of the oXygen XML Editor software employs Java 8, which does not support the right-to-left connecting characters necessary for typing Syriac. However, there is an alternate distribution of oXygen that employs OpenJDK instead of Java, and OpenJDK does support the use of Syriac scripts. The OpenJDK version of oXygen is available on the oXygen XML Editor downloads page underneath the standard release (look for the link that says “Includes OpenJDK...”). See the links for <a href="https://www.oxygenxml.com/xml_editor/download_oxygenxml_editor.html?os=Windows">Windows</a>, <a href="https://www.oxygenxml.com/xml_editor/download_oxygenxml_editor.html?os=MacOSX">MacOS</a>, and <a href="https://www.oxygenxml.com/xml_editor/download_oxygenxml_editor.html?os=Linux">Linux</a>.</dd>            </dl>
            <div>
                <a href="#feedback" data-toggle="modal">Feedback?</a>
                <div data-template="app:contact-form"/>
            </div>
        </div>
        <div class="col-md-4">
            <xi:include href="menu.html"/>
        </div>
    </div>

    </div>
</div>
