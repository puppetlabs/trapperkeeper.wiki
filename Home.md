[![Build Status](https://travis-ci.org/puppetlabs/trapperkeeper.png?branch=master)](https://travis-ci.org/puppetlabs/trapperkeeper)

# Trapperkeeper

freenode: #trapperkeeper

## Installation

Add the following dependency to your `project.clj` file:

    [puppetlabs/trapperkeeper "0.4.2"]

## Overview

Trapperkeeper is a clojure framework for hosting long-running applications and
services.  You can think of it as a "binder", of sorts--for ring applications
and other modular bits of clojure code.

It ties together a few nice patterns we've come across in the clojure
community:

* Stuart Sierra's ["reloaded" workflow](http://thinkrelevance.com/blog/2013/06/04/clojure-workflow-reloaded)
* Component lifecycles (["Component"](https://github.com/stuartsierra/component), ["jig"](https://github.com/juxt/jig#components))
* [Composable services](http://blog.getprismatic.com/blog/2013/2/1/graph-abstractions-for-structured-computation) (based on the excellent [Prismatic graph library](https://github.com/Prismatic/plumbing))

We also had a few other needs that Trapperkeeper addresses (some of these arise
because of the fact that we at Puppet Labs are shipping on-premise software, rather
than SaaS.  The framework is a shipping part of the application, in addition to
providing useful features for development):

* Well-defined service interfaces (using clojure protocols)
* Ability to turn services on and off via configuration after deploy
* Ability to swap service implementations via configuration after deploy
* Ability to load multiple web apps (usually Ring) into a single webserver
* Unified initialization of logging and configuration so services don't have to
  concern themselves with the implementation details
* Super-simple configuration syntax

A "service" in Trapperkeeper is represented as simply a map of clojure functions.
Each service can advertise the functions that it provides via a protocol, as well
as list other services that it has a dependency on.  You then configure
Trapperkeeper with a list of services to run and launch it.  At startup, it
validates that all of the dependencies are met and fails fast if they are not.
If they are, then it injects the dependency functions into each service and
starts them all up in the correct order.

Trapperkeeper provides a few built-in services such as a configuration service,
a shutdown service, and an nREPL service.  Other services (such as a web server
service) are available and ready to use, but don't ship with the base framework.
Your custom services can specify dependencies on these and leverage the functions
that they provide.  For more details, see the section on [built-in services](#built-in-services)
later in this document.

## Table of Contents

* [tl;dr: Quick Start](#tldr-quick-start)
 * [Lein Template](#lein-template)
 * [Hello World](#hello-world)
* [Credits and Origins](#credits-and-origins)
* [Bootstrapping](#bootstrapping)
* [Defining Services](#defining-services)
 * [`defservice`](#defservice)
 * [Service Lifecycle](#service-lifecycle)
 * [Example Service](#example-service)
 * [Multi-arity Protocol Functions](#multi-arity-protocol-functions)
 * [`service`](#service)
* [Referencing Services](#referencing-services)
 * [Individual Functions](#individual-functions)
 * [A Map of Functions](#a-map-of-functions)
 * [Prismatic Graph Binding Form](#prismatic-graph-binding-form)
 * [Via Service Protocol](#via-service-protocol)
* [Built-in Services](#built-in-services)
 * [Configuration Service](#configuration-service)
 * [Shutdown Service](#shutdown-service)
 * [nREPL Service](#nrepl-service)
* [Error Handling](#error-handling)
* [Service Interfaces](#service-interfaces)
* [Command Line Arguments](#command-line-arguments)
* [Other Ways to Boot](#other-ways-to-boot)
* [Test Utils](#test-utils)
* [Trapperkeeper Best Practices](#trapperkeeper-best-practices)
 * [To Trapperkeeper Or Not To Trapperkeeper](#to-trapperkeeper-or-not-to-trapperkeeper)
 * [Separating Logic From Service Definitions](#separating-logic-from-service-definitions)
 * [On Lifecycles](#on-lifecycles)
 * [Testing Services](#testing-services)
* [Using the "Reloaded" Pattern](#using-the-reloaded-pattern)
* [Experimental Plugin System](#experimental-plugin-system)
* [Polyglot Support](#polyglot-support)
* [Dev Practices](#dev-practices)
* [Hopes and Dreams](#hopes-and-dreams)