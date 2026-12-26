+++
date = '{{ .Date }}'
draft = true
title = '{{ replace .File.ContentBaseName "-" " " | title }}'
description = ''
categories = ['Book Notes']

# Having a [book] section is what puts a post on the Books page.
# Save the cover next to this file as cover.jpg (or .png).
[book]
  title = '{{ replace .File.ContentBaseName "-" " " | title }}'
  author = ''
  link = ''
  linkText = 'Get the book'
  # One line worth quoting. Shown large when this is the latest book.
  line = ''
+++

## What’s the Big Idea?

A quick snapshot of the book’s core concept or purpose: not just what it says, but what it’s really about.

## Who Should Read This?

## My Key Takeaways

## Things That Made Me Think

## Lines That Hit Hard

## I Wasn’t Expecting That

## How I’m Actually Using This

## TL;DR in 3 Sentences
