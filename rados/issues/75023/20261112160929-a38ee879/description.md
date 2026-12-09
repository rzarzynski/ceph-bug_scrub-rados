Currently, all Ceph clients exclusively use Replicated pools for metadata. The goal of this epic is to enable support for Erasure Coded metadata pools. This will also enable the use of a single EC pool for both data and metadata.

This will require: 
* Support for Omap operations in EC pools
* Support for Cls method calls in EC pools
* Any other changes required to enable Ceph clients to work with EC metadata pools
* Thorough test coverage of Ceph clients using EC metadata pools

Design Document: https://github.com/ceph/ceph/pull/66726
