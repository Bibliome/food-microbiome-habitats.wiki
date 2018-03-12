## Reading BioProject XML files

```xml
<bioproject class="XMLReader">
  <sourcePath>...</sourcePath>
  <xslTransform>res://XMLReader/bioproject2alvisnlp.xslt</xslTransform> <!-- since commit XXX -->
</bioproject>
```

* Document
  * `@id` : *BioProject* accession number
  * `@archive` : database (*NCBI*, *EBI*, etc)
* Sections
  * `Name` : project name
  * `Title` : project title
  * `Description` : project description
  * `Organism` : project target organism
    * `@name` : organism name (with strain name if given)
    * `@taxid` : NCBI taxonomy identifier **Not sure the strain taxid is given, might be the species or subspecies**
    * Layer `taxa` spanning the whole section, with `@taxid`
    * **The organism is not always recorded, might need to search in other sections**



