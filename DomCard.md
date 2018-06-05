`DomCard` is the class for styling the main elements on the page (currently, the output and the [IDE](https://github.com/StanfordCS194/SeePlusPlus/wiki/IDE)). It will create a colored bar at the top, which displays the title, and then whatever information is included as a child of the card. The parameters are the title, which is required, any potential subtitles, the styling for the title, the styling for the body, and the height of the box. A sample usage is below:

```
<DomCard title="My Card">
  <p>This is my text. I can put whatever I want here</p>
</DomCard>
```

Generally, all main elements on the page should be styled using these cards in order to ensure a consistent look across the page. Please check with our UX designer (Lucy) before adding elements to the page.
