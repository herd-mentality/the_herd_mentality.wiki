The Herd Mentality blog is contained in the [hm_blog repository](https://github.com/herd-mentality/hm_blog). This repository has a certain branching strategy that allows any updates or new blog posts to be tested before being promoted up to the live site.

## Branching strategy

Branching strategy refers to how new branches are created, as well as any special roles that certain branches may have. This is important for contributors to know so that results are consistent and tested every time. The strategy for the hm_blog repository is based on the [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) and consists of two central branches - a `main` branch and a `deploy` branch, as well as any number of 'feature' branches which originate from the `main` branch.

* `main` branch - the main development branch as in most other repositories; 'feature' branches which contain development updates are created off this branch and then merged back to `main` once changes have been completed and updated
    * 'feature' branches - these are branches created off `main` where updates to the blog (new blog posts or blog website features) may be added and tested
* `deploy` branch - the sole purpose of this branch is to host the version of the blog that is live at [herdmentality.xyz](herdmentality.xyz);  this branch is updated by merging `main` into `deploy` once updates are approved in `main`

## Adding a new blog post

Blog posts files are stored as .md/.mdx files in [hm_blog/data/blog](https://github.com/herd-mentality/hm_blog/tree/main/data/blog). Front matter is stored at the head of each file.

### General steps

#### Front matter

#### Committing 

### MDX


### Rendering a markdown file using R Markdown

### Multi-part posts (i.e. making use of nested routes)


### Layouts

### Author data


### References