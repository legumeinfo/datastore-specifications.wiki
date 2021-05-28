* READMEs should be yaml-compliant. When you make a new README, test it here: http://www.yamllint.com
* Reminder about yaml syntax: https://www.cloudbees.com/blog/yaml-tutorial-everything-you-need-get-started/
* Empty values should just be blank – not “none” or “N/A” etc.
* yaml doc starts with: “---"
* Most of the longer, free-form text (e.g. “provenance”) has been quoted. Enter long text as a single line, not multiple lines. 
* If a field has multiple values, enter it as an array, like this:

      scientific_name:
        - Glycine max
        - Glycine soja 


* Track your modifications in a plain-text (.txt) file named CHANGES.collection_name.txt
* README files are now named this way: README.collection_name.yml – examples:
    * gwas/mixed.gwas.Bao_Kurle_2015/README.mixed.gwas.Bao_Kurle_2015.yml
    * annotations/Lee.gnm1.ann1.6NZV/README.Lee.gnm1.ann1.6NZV.yml
* The templates are here:
        /usr/local/www/data/about_the_data_store/templates
        https://legumeinfo.org/data/about_the_data_store/templates/template__README.collection_name.yml

Some more details about “synopsis”: The text for the synopsis should be brief but informative about the contents of the collection. It gets used to make the header file for each Genus/species/data_type. When you add a collection, remember to re-run the script for that species, e.g.

  /usr/local/www/data/about_the_data_store/scripts/summarize_metadata_spp.sh Glycine max

… and then check to see if it worked (i.e. check if your collection description was added):

https://soybase.org/data/v2/Glycine/max/genomes/