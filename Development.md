## Development

### Protégé

The Xenopus Anatomy Ontology is maintained in Web Ontology Language (OWL) and Open Biomedical Ontologies (OBO) file formats. OWL files use standard RDF/XML syntax. The open-source OWL ontology editor [Protégé](http://protege.stanford.edu/) is the preferred tool for XAO development.

Before creating new terms (OWL classes) in Protégé, configure it to generate proper IRIs (Internationalized Resource Identifiers). Use the [dictionary](https://github.com/xenopus-anatomy/xao/wiki/Utilities#dictionary) utility to find the most recently used XAO anatomy ID. Then in Protégé do the following:

 - Open Preferences and select the New Entities tab.
 - Set the Entity IRI to end with *Auto-generated ID*.
 - Set the Auto-generated ID to be *Numeric (iterative)*.
	 - Prefix: *XAO_*
	 - Suffix: *(leave blank)*
	 - Digit count: *7*
	 - Start: one number greater than the XAO ID you found above.

After creating each new class, add the following annotations:

 - has_obo_namespace: `xenopus_anatomy`
 - id: `XAO:<number>`

If the IRI of the new class is, for example, *http://purl.obolibrary.org/obo/XAO_0005084*, then the id annotation value should be *XAO:0005084*.

### Workflow

Ontology updates should be made in one or more [Git](https://git-scm.com/) branches. A long-lived or jointly developed branch should be pushed to the server.

Keep the `xenopus_anatomy` OWL and OBO files in sync within the current branch, as the Python utilities rely on the latter. Install and use the [ROBOT](https://github.com/ontodev/robot) tool to convert from OWL to OBO, with the following command:

```{console}
$ robot convert --input xenopus_anatomy.owl --format obo --output xenopus_anatomy.obo
```

## Making a release

When it is time to make a new XAO release, merge any changes that should be included in the release with the `master` branch. Sync the OWL and OBO versions of the ontology if necessary and commit the changes.

Run the [checkup](https://github.com/xenopus-anatomy/xao/blob/master/doc/utilities.md#checkup) utility to ensure that the ontology has a complete `is_a` structure and all terms have definitions and valid stage ranges. Fix and commit any outstanding issues.

In Protégé, update the Ontology Version IRI so it contains the date of the release:

`http://purl.obolibrary.org/obo/xao/releases/YYYY-MM-DD/xao.owl`

Update the ontology annotations with the new XAO version number, e.g.:

`Version: 7.0`

Add or update any other comments as needed.

Sync the OWL and OBO files one more time, commit, and push the changes to the server.

Set a Git tag with a `v` prefix. The version must be exactly the same as the one you put in the OBO file header, e.g.:

```{console}
$ git tag v7.0
```

Push the updates to the server.

A variety of external sites should then pick up the release automatically. A couple of days after the release, check the sites listed on the [README](https://github.com/xenopus-anatomy/xao/blob/master/README.md#browsesearchmetadata) page. If any ontology metadata on [OBO Foundry](http://www.obofoundry.org/ontology/xao.html) needs to be updated, submit an [issue request](https://github.com/OBOFoundry/OBOFoundry.github.io/issues).
