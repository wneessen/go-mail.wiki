<p align="left"><img src="https://raw.githubusercontent.com/wneessen/go-mail/refs/heads/main/assets/gopher2.svg" width="250" alt="go-mail logo"/></p>

# go-mail - Easy to use, yet comprehensive library for sending mails with Go

Welcome to the go-mail wiki. On the following pages we provide some insights and documentation to go-mail.

## Table of contents
* [What is go-mail?](#what-is-go-mail)
  * [History of go-mail](#history-of-go-mail)
* [What is go-mail for?](#what-is-go-mail-for)
* [What features does go-mail's have](#what-features-does-go-mails-have)

## What is go-mail?
go-mail is a modern, feature-rich library for composing and sending mail with Go.
It offers a simple, idiomatic interface for everyday use while providing the depth
and flexibility needed for advanced email workflows.

Designed around Go best practices, go-mail keeps a small dependency footprint by
building primarily on the Go Standard Library and the official Go extended packages.
It brings together mail composition, encoding, signing and SMTP delivery into a
single, convenient package - giving you the capabilities of a full mail user agent
(MUA), programmatically.

Its feature set is extensive, ranging from a wide selection of SMTP authentication
mechanisms and TLS options to DKIM and S/MIME signing, attachments and inline embeds,
templating, middleware, EML import/export and more (see the full list below).

The `smtp` package of go-mail was originally forked from Go's standard library
`net/smtp` package and has since been extended by the go-mail team to fit the
library's needs - additional SMTP authentication methods, logging, concurrency
safety and more.

#### History of go-mail
The main idea of this package was to provide a simple interface for sending mails to mail service I built, which allows to send mails with JavaScript on static websites ([JS-Mailer](https://github.com/wneessen/js-mailer)). I initially used [go-mail/mail](https://github.com/go-mail/mail) but I quickly realized that some crucial features were missing and I really disliked some design decisions. So one weekend in March of 2022, I sat down and worked on the first version of go-mail and commited into this repository. Meanwhile go-mail has grown a lot and is probably the Go mail package with the most features.

## What is go-mail for?

go-mail acts as mail client for your Go programs. The Go standard library provides `net/smtp` which allows very low-level and basic SMTP operations. In other words, it takes the communication with the SMTP server of your hands but it leaves everything else to the user. This is where go-mail comes in. We use `net/smtp` ourselves (even though we forked and extended it a lot) and add a MUA-like layer on top. We handle stuff like encodings, headers, attachments, etc. for you.

So, if you write a application or library in Go and you are required to create and/or send mails, go-mail is for you! We've seperated the SMTP client from the mail message, which allows you to generate mails even if you are not planning to send them out (i. e. you need RFC compliant EML files).

## What features does go-mail's have?

Over time, go-mail has grown an extensive featureset. Here are some highlights of what go-mail can offer you:

* [X] Very small dependency footprint (mainly Go Stdlib and Go extended packages)
* [X] Modern, idiomatic Go
* [X] Sane and secure defaults
* [X] Implicit SSL/TLS support
* [X] Explicit STARTTLS support with different policies
* [X] Makes use of contexts for a better control flow and timeout/cancelation handling
* [X] SMTP Auth support
  * [X] CRAM-MD5
  * [X] LOGIN
  * [X] PLAIN
  * [X] NTLM
  * [X] SCRAM-SHA-1/SCRAM-SHA-1-PLUS
  * [X] SCRAM-SHA-256/SCRAM-SHA-256-PLUS
  * [X] XOAUTH2
* [X] RFC5322 compliant mail address validation
* [X] Support for common mail header field generation (Message-ID, Date, Bulk-Precedence, Priority, etc.)
* [X] Concurrency-safe reusing the same SMTP connection to send multiple mails
* [X] Support for attachments and inline embeds (from file system, `io.Reader`, `embed.FS` or `fs.FS`)
* [X] Support for different encodings
* [X] Middleware support for 3rd-party libraries to alter mail messages
* [X] Support sending mails via a local sendmail command
* [X] Support for requesting MDNs (RFC 8098) and DSNs (RFC 1891)
* [X] DomainKeys Identified Mail (DKIM) signature support
* [X] Message object satisfies `io.WriterTo` and `io.Reader` interfaces
* [X] Support for Go's `html/template` and `text/template` (as message body, alternative part or attachment/embed)
* [X] Output to file support which allows storing mail messages as e. g. `.eml` files to disk to open them in a MUA
* [X] Debug logging of SMTP traffic
* [X] Custom error types for delivery errors
* [X] Custom dial-context functions for more control over the connection (proxing, DNS hooking, etc.)
* [X] Output a go-mail message as EML file and parse EML file into a go-mail message
* [X] S/MIME message signing support (RSA and ECDSA)
* [X] UNIX domain socket support
* [X] Pluggable SMTP error registry for advanced handling of non-RFC-conforming servers
