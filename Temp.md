# Table of Contents
<details>
<summary><b>(click to expand)</b></summary>
<!-- MarkdownTOC -->

1. [TLDR:](#tldr)
1. [Full answer:](#full-answer)
1. [Background on how to center and align images in markdown:](#background-on-how-to-center-and-align-images-in-markdown)
1. [1. Centering and aligning images _in GitHub readmes_ using the deprecated HTML `align` attribute:](#1-centering-and-aligning-images-in-github-readmes-using-the-deprecated-html-align-attribute)
    1. [1.1. Align images left, right, or centered, with NO WORD WRAP:](#11-align-images-left-right-or-centered-with-no-word-wrap)
    1. [1.2. Align images left, right, or centered, WITH word wrap:](#12-align-images-left-right-or-centered-with-word-wrap)
    1. [1.3. Align images side-by-side:](#13-align-images-side-by-side)
    1. [1.4. Use a markdown table to improve vertical spacing of odd-sized/odd-shaped images:](#14-use-a-markdown-table-to-improve-vertical-spacing-of-odd-sizedodd-shaped-images)
1. [2. Centering and aligning images using modern CSS in any markdown document where you also have control over CSS styles:](#2-centering-and-aligning-images-using-modern-css-in-any-markdown-document-where-you-also-have-control-over-css-styles)
    1. [TLDR;](#tldr-1)
    1. [Here are various HTML and CSS options which work perfectly inside markdown files, so long as CSS is not explicitly forbidden:](#here-are-various-html-and-css-options-which-work-perfectly-inside-markdown-files-so-long-as-css-is-not-explicitly-forbidden)
    1. [1. Center and configure \(resize\) ALL images in your markdown file:](#1-center-and-configure-resize-all-images-in-your-markdown-file)
    1. [2. Center and configure images on a case-by-case basis, one at a time:](#2-center-and-configure-images-on-a-case-by-case-basis-one-at-a-time)
    1. [3. In addition to all of the above, you can also create CSS style _classes_ to help stylize individual images:](#3-in-addition-to-all-of-the-above-you-can-also-create-css-style-classes-to-help-stylize-individual-images)
    1. [4. Create 3 CSS classes, but don't change the `img` markdown defaults](#4-create-3-css-classes-but-dont-change-the-img-markdown-defaults)
    1. [5. Consolidate Common Settings in CSS Classes:](#5-consolidate-common-settings-in-css-classes)
1. [More Details:](#more-details)
    1. [1. My thoughts on HTML and CSS in Markdown](#1-my-thoughts-on-html-and-css-in-markdown)
    1. [2. Standard image insertion in markdown:](#2-standard-image-insertion-in-markdown)
    1. [3. More details on what's happening in the HTML/CSS when centering and resizing an image in markdown:](#3-more-details-on-whats-happening-in-the-htmlcss-when-centering-and-resizing-an-image-in-markdown)
1. [References:](#references)

<!-- /MarkdownTOC -->
</details>


<a id="tldr"></a>
# TLDR:  
Just jump straight down to look at the 4 examples (1.1, 1.2, 1.3, and 1.4) in the section below called **"1. Centering and aligning images _in GitHub readmes_ using the deprecated HTML `align` attribute"**!


<a id="full-answer"></a>
# Full answer: