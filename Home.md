# File Transfer DXL Python Client Library

See the navigation bar on the right for an overview of the File Transfer
DXL Python Client Library and examples.

## Overview

The File Transfer DXL Python client library provides the ability to transfer
files via the
[Data Exchange Layer](http://www.mcafee.com/us/solutions/data-exchange-layer.aspx)
(DXL) fabric.

OpenDXL brokers are configured by default to limit the maximum size of a message
to 1 MB. The File Transfer DXL Python client allows the contents of a file to be
transferred in segments small enough to fit into a DXL message.

This client can be used in conjunction with the
[File Transfer DXL Service](https://github.com/opendxl-community/opendxl-file-transfer-service-python),
an application which registers a service with the DXL fabric and a request
callback which can store files sent to it.

## Installation

To start using the File Transfer DXL Python Client Library:

* Download the
  [Latest Release](https://github.com/opendxl-community/opendxl-file-transfer-client-python/releases/latest)
* Extract the release .zip file
* View the `README.html` file located at the root of the extracted files.
  * The `README` links to the documentation which includes installation
    instructions, API details, and samples.
  * The SDK documentation is also available on-line
    [here](https://opendxl-community.github.io/opendxl-file-transfer-client-python/pydoc).
