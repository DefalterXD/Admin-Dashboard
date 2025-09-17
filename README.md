# Admin-Dashboard

A simple layout of the dashboard admin panel using both flex and grid layouts.

**Link to project:** https://defalterxd.github.io/Admin-Dashboard/

<img src="./Preview.png" alt="Preview of the project">

## How It's Made:

**Tech used:** HTML, CSS

This layout was mainly utilized grid layout with the contents inside of those elements with flex layout instead.

So this admin panel can split into three components: navbar, header and main. Where main itself consist of two sections: card section and aside section.

While making layout there was a problem with the content inside of them so for that I use flex especially at the header section with search field inside of it.

And the most tedious part of it all was changing the color for svgs manually because of img tags use. Maybe usage of raw svg tags would be less of the pain for color styling but putting this into html would be agonizing to navigate and read. Not mention how it could potentially affect already established layout.

## Lesson Learned:

When I was working for this layout I learned:

<ul>
    <li>Utilizing Grid layout</li>
    <li>Mixing and how affecting each other grid and flex layouts</li>
    <li>Using nesting CSS feature</li>
    <li>Using private variables inside CSS</li>
    <li>Making truncation for text inside 'announcements'</li>
    <li>And use new pseudo-classed :not(), :has() </li>
</ul>