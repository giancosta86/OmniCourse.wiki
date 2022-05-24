OmniCourse deals with **taxonomies**; each taxonomy is the root of a tree of *subjects*, whose leaves are *works*.

## Taxonomies

A **taxonomy**:

* has a **name**
 
* *must* contain one or more **subjects**


## Subjects

A **subject**:

* has a **name**

* *must* contain:
  
  * either one or more **subjects**, recursively

  * or one or more **works**

Subjects are **sorted** by **duration** descending, then by **name**.

Subjects within the same *taxonomy level* are considered **duplicate** if they have the same **name**.

## Taxonomy levels

Both *taxonomies* and *subjects* are identified as **taxonomy levels**.

A taxonomy level is said to be **meaningful** if it contains:

* either *at least one subject*

* or *any number of works*

Only *meaningful* taxonomy levels support backtracking - and are the only ones clickable in the breadcrumb-based path bar.

## Works

A **work** can be any didactic work (such as a course, a book, a tutorial, ...) and:

* it *must* include:

  * a **title**

  * a duration in **minutes**

* it *can* include:

  * a **completion date** (in **YYYY-MM-DD** ISO format)
  
  * a **kind** - an arbitrary string such as *Book*, *Course*, *Tutorial*

  * a **url** - to locate it on the Internet

  * a **certificate url** - if you have a certificate you want to show

Works are **sorted** as follows:

* works *without completion date* go first, sorted by **duration** descending, then by **title**

* works *with completion date* are the second block, and are sorted by **completion date** descending, then by **title**

*Works within a subject* are considered **duplicate** if they have:

* **no completion date** and the same **title**

* the same **title**, **completion date** and **minutes**