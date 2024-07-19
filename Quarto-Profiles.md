## Quarto Rocks 
Quarto is great, on that we all agree. It can render books and websites and blogs and dashboards and presentations. If you're clever, you can have it render all these formats in the same workflow job. Amazing.

#### Yes but...
With this functionality comes added complexity. Suddenly, a single `_quarto.yml` file will not suffice: the data portal *definitely* should not be included in the PDF. And the PDF formatting is messing up the website. And don't even get me started on the dashboard...

#### Profiles
You need profiles. These are separate YAML files that correspond to separate build settings. Do you want to build a website **and** a full-length PDF **and** an executive summary PDF? Make three different profiles! 

## Nuts and Bolts
### Revamped _quarto.yml
When Quarto renders, it searches for the file `_quarto.yml`. When using profiles, we restructure `_quarto.yml` to point Quarto towards other profile files. Our revamped `_quarto.yml` file should look something like this:
```
project: 
  type: book
  
book:
  title: "2024 Alaska Electricity Trends Report"
  author: "Alaska Center for Energy and Power"
  description: An interactive report that summarizes federal, state, and utility electricity data for Alaska.
  keyword: Alaska, energy, capacity, generation, price, rates

profile:
  group: 
    - [pdf, html]
```

### New project .yml files
Then, we make the individual profile files. The naming structure is like this:  
For a profile "pdf", make a YAML file called `_quarto-pdf.yml`. For the profile "html" make a YAML file called `_quarto-html.yml`.  
Quarto will find these files during render and build accordingly. 

### Tailor project files
Now that Quarto is pointed towards the profiles, we need to 