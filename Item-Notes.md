# About items

Items are user-defined fields, held against major objects such as jobs, candidates, or their job application(s); for example "Are you legally allowed to work in Australia?".

Items have a type, as described by an extension variant of [JSON Schema](http://json-schema.org/) - for example, the item above would be a yes/no item. Other types include free text, document upload, multi-choice and others.

Items may be required from the candidate when they apply for a job, or register. In this case, the required items are laid out in the itemsRule element of the candidateModel or applicationModel of the edit spec, e.g.:

* if applying for a job based in Australia, candidate may be asked "what is your eligibility to work in Australia?"
* if registering interest in financial advisor jobs in NZ, candidate might need to upload an industry certification.
The items required when applying or registering may vary by candidate or other factors, e.g.:

* if applying for a job, and the candidate is internal, they may be asked "have you checked with your manager?"
* if applying on a smartphone, then a reduced set of questions may be asked
* if applying for a job, and the candidate has already been pre-vetted (e.g. employee referral perhaps in-store) then they may get a truncated application form

# Item schema

Items are described by an extension variant of [JSON Schema](http://json-schema.org/), where each item is a property. The extensions are described below.

## description

Item descriptions are formatted using a safe subset of [markdown](https://daringfireball.net/projects/markdown/syntax), with individual lines demarcated with \n.

Currently, "safe subset" simply means that angle brackets (< or >) are not allowed. Note that this prevents the markdown blockquote syntax from being used in a job description, or text like "candidates must have >10 years experience". The safe subset rules may be relaxed in the future to allow these cases.

## propertyOrder

When a set of properties (items) is described in a single aggregating schema (e.g. the itemsRule element of an edit spec), then each property can have a propertyOrder property, which acts as per as per https://github.com/jdorn/json-editor#property-ordering. This should be used to control the property's display order **within their enclosing object**, e.g.:

````
"firstName": {
   "type": "string",
   "access": "candidateOwned",
   "propertyOrder": 1001
}
````
propertyOrder is really a presentation hint that is sometimes injected into the item's schema. Fetching the itemMeta for an item will not include it.

## access

Individual items must have an "access" property, which is one of:

* candidateOwned
* internalOwned
* internalShared
* eeo

Access should only be specified on actual items, not on grouping objects, and should only be specified on top level properties (i.e. not on properties within an array).

## Special TAS formats for type=object

In json schema, items of type "object" can specify a "format" to further describe their appearance and behaviour.

TAS defines a number of these formats, as listed below.

### tas-fileupload

Used for file uploads, i.e. data about to be applied to the server. Items using this format must have a list of properties exactly matching fileUpload.json schema.

These additional, optional properties can be used to tell the client what files are acceptable:

* "accept" can be used to limit the allowable file formats (as a comma separated list of mime types).
* "maxSize" can be used to specify the maximum size of the file in bytes.

````
{
    "coverLetter": {
        "type": "object",
        "propertyorder": 100,
        "format": "tas-fileUpload",
        "access": "candidateOwned",
        "accept": [ "image/png", "text/html" ],
        "maxSize": 1000000,
        "description": "Please upload a cover letter. The shorter the better",
        "properties": {
            "data": {
                "type": "string",
                "media": {
                    "binaryEncoding": "base64"
                }
            },
            "fileName": {
                "type": "string"
            },
            "via": {
                "type": "string"
            }
        }
    }
}
````

### tas-enumdetails

Used to handle situations such as yes/no/details.

## Arrays

Items can be arrays (i.e. table questions, such as "which of the following do you have experience in?"). For array to be valid, we require that:

* Tuple typing must not be used
* Arrays are not nested (only one level of arrays)
* In the schema for the array items:
 * Array items must be of object type
 * one and only one property within the array item must have the extension "primaryKey" value set to true
 * that property must be required
 * the special property "itemOp" must be present
 * it must be an enum of ["add", "replace", "remove"]
 * it must be required

# Handling incoming items (producing POST /candidates/me)

This section describes how a producer of POST /candidates/me should process the incoming stream of item data, which may include presentation-level information (such as grouping of items) that must be stripped out beofre processing the base items themselves.

The steps are:

* Re-fetch the edit spec
* Strip out root and branches of the json object structure, leaving only leaves, except for objects with format=tas-XXX.

These steps are described below:

## Re-fetch the edit spec

To process the incoming items, the producer of POST /candidates first must fetch an edit spec. The result will likely be the same edit spec the consumer fetched earlier to build the UI that the candidate used to enter the items (e.g., the application form to apply for a job).

Every item in the incoming items section should be validated against its matching entry in the editSpec's itemsRule section. If an incoming item does not have a matching entry in the edit spec, this could indicate a malicious app trying to write to an item it does not have access to, and the edit should be failed.

## Strip out object structure

Clients may send up a bunch of item data that contains presentation information (like grouping) that needs to be stripped out.

Firstly, any object structure in the incoming items is removed. So this..

````
{
    "Eligibility": {
        "Years in industry": 28.2,
        "Able to lift heavy objects": true
    },
    "Availability": {
        "Shift details": {
            "Shift work": "Yes, any hours"
        }
    }
}
````
..becomes this..

````
{
    "Years in industry": 28.2,
    "Able to lift heavy objects": true,
    "Shift work": "Yes, any hours"
}
````

### Preserve object structure for format=tas objects

An exception to the above is when the edit spec shows format=tas-upload or tas-enum for an object. In that case, the object represents a single item, but one that has multiple fields. e.g. If items is like this..

````
{
    "Eligibility": {
        "Years in industry": 28.2,
        "Able to lift heavy objects": true
    },
    "Availability": {
        "Shift details": {
            "Shift work": "Yes, any hours"
        }
    },
    "coverLetter": {
       "data": "iu7g6xswqs6216Ug564fojho7if8dfi876GKJH..",
       "fileName": "coverletter.docx",
       "via": "dropbox.com"
}
````

.. and the matching entry for cover letter in itemsRule is like this..

````
{
    "type": "object",
    "format": "tas-fileUpload",
    "accept": "image/png,text/html",
    "description": "Please upload a cover letter. The shorter the better",
    "properties": {
        "data": {
            "type": "string",
            "media": {
                "binaryEncoding": "base64"
            }
        },
        "fileName": {
            "type": "string"
        },
        "via": {
            "type": "string"
        }
    }
}
````

Then after processing there will be 3 items to process, one of which is multi-valued:

````
{
    "Years in industry": 28.2,
    "Able to lift heavy objects": true,
    "Shift work": "Yes, any hours",
    "coverLetter": {
        "data": "iu7g6xswqs6216Ug564fojho7if8dfi876GKJH..",
        "fileName": "coverletter.docx",
        "via": "dropbox.com"
    }
}
````

## Handling arrays

The items section can contain arrays, e.g.:

````
{
    "specific experience": [
        {
            "type": "Food handling",
            "years": 1.5
        },
        {
            "type": "Cash handling",
            "years": 1
        }
    ]
}
````

For the items section to be valid, we require that:

* In the items, when the property "itemOp" has a value of "add", the value for the primary key property must be null (since primary keys are generated by the server).