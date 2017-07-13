QE has not write permission to all Tendrl repositories, see [Jeff's answer](https://www.redhat.com/archives/tendrl-devel/2016-December/msg00086.html). This page contains list of github issues and pull requests which should be watched by QE more than others.

## API change
  - [Add a monitoring provisioning flow](https://github.com/Tendrl/specifications/pull/20)
  - [Specification for exposing apis to access time-series data](https://github.com/Tendrl/specifications/pull/63)
  - [Import cluster workflow](https://github.com/Tendrl/specifications/issues/54)

## UI change
  - [Specification: import cluster workflow using UI](https://github.com/Tendrl/specifications/pull/64)

## Cooperation with devels
  - [Specification: Centos CI utilization](https://github.com/Tendrl/specifications/pull/61)
  - [CentOS CI Pipeline](https://github.com/Tendrl/specifications/issues/53)

## Blockers

Issues listed here block testing.

  - ~~https://github.com/Tendrl/tendrl-api/issues/24 (not blocker for testing but blocker for DoD)~~
  - ~~https://github.com/Tendrl/gluster-integration/issues/108~~
  - ~~https://github.com/Tendrl/ceph-integration/issues/78~~
  - ~~https://github.com/Tendrl/node-agent/issues/155~~
  - ~~https://github.com/Tendrl/node-agent/issues/185~~
  - ~~https://github.com/Tendrl/ceph-integration/issues/100~~
  - ~~https://github.com/Tendrl/gluster-integration/issues/133~~
  - ~~https://github.com/Tendrl/dashboard/issues/117~~
  - ~~https://github.com/Tendrl/api/issues/68~~
  - ~~https://github.com/Tendrl/documentation/issues/76~~
  - ~~https://github.com/Tendrl/api/issues/82~~
  - ~~https://github.com/Tendrl/gluster-integration/issues/151~~
  - ~~https://github.com/Tendrl/performance-monitoring/issues/58~~
  - ~~https://github.com/Tendrl/ceph-integration/issues/112~~
  - ~~https://github.com/Tendrl/api/issues/86~~
  - ~~https://github.com/Tendrl/dashboard/issues/176~~
  - ~~https://github.com/Tendrl/node-agent/issues/237~~
  - ~~https://github.com/Tendrl/node-agent/issues/238~~
  - ~~https://github.com/Tendrl/commons/issues/232~~
  - ~~https://github.com/Tendrl/api/issues/99~~
  - ~~https://github.com/Tendrl/commons/issues/252~~ for ceph nodes
  - ~~https://github.com/Tendrl/performance-monitoring/issues/72~~
  - ~~https://github.com/Tendrl/api/issues/108~~
  - ~~https://github.com/Tendrl/ceph-integration/issues/143~~ - blocker for ceph osd machines
  - ~~https://github.com/Tendrl/api/issues/113~~
  - ~~https://github.com/Tendrl/dashboard/issues/203~~
  - ~~https://github.com/Tendrl/api/issues/94 ceph cluster only~~
  - ~~https://github.com/Tendrl/dashboard/issues/222~~ - blocker for UI testing of storage nodes(we can test login 
page only)
  - ~~https://github.com/Tendrl/api/issues/91~~
  - ~~https://github.com/Tendrl/node-agent/issues/406~~
  - ~~https://github.com/Tendrl/dashboard/issues/312~~
  - ~~https://github.com/Tendrl/api/issues/163 (blocking UI and for ceph cluster only)~~
  - ~~https://github.com/Tendrl/node-agent/issues/409~~
  - ~~https://github.com/Tendrl/node-agent/issues/435~~
  - ~~https://github.com/Tendrl/dashboard/issues/353~~
  - ~~https://github.com/Tendrl/node-agent/issues/453~~
  - ~~https://github.com/Tendrl/dashboard/issues/361 - blocks testing charts~~
  - ~~https://github.com/Tendrl/ceph-integration/issues/245 - blocks ceph cluster creation~~
  - ~~https://github.com/Tendrl/node-agent/issues/392 (blocks negative testcase for importing cluster and utilization charts in dashboard)~~
  - ~~https://github.com/Tendrl/node-agent/issues/452~~
  - ~~https://github.com/Tendrl/dashboard/issues/335 - blocks us to import Ceph cluster from UI~~
  - https://github.com/Tendrl/api/issues/159
  - https://github.com/Tendrl/api/issues/220



## High priority issues

  - ~~https://github.com/Tendrl/gluster-integration/issues/151~~
  - ~~https://github.com/Tendrl/performance-monitoring/issues/66~~
  - ~~https://github.com/Tendrl/node-agent/issues/297~~
  - ~~https://github.com/Tendrl/api/issues/33~~
  - ~~https://github.com/Tendrl/api/issues/78~~
  - ~~https://github.com/Tendrl/alerting/issues/45~~
  - ~~https://github.com/Tendrl/performance-monitoring/issues/96~~
  - ~~https://github.com/Tendrl/dashboard/issues/229~~
  - ~~https://github.com/Tendrl/api/issues/138~~
  - ~~https://github.com/Tendrl/commons/issues/436~~
  - ~~https://github.com/Tendrl/node-agent/issues/373~~
  - ~~https://github.com/Tendrl/node-agent/issues/400~~
  - https://github.com/Tendrl/ceph-integration/issues/140
  - https://github.com/Tendrl/dashboard/issues/141
  - https://github.com/Tendrl/api/issues/115
  - https://github.com/Tendrl/node-agent/issues/369
  - https://github.com/Tendrl/api/issues/135
  - https://github.com/Tendrl/commons/issues/411 (fbalak - I will test it before removing from this page, it needs a few days)
  - https://github.com/Tendrl/api/issues/152
  - https://github.com/Tendrl/api/issues/154
  - https://github.com/Tendrl/node-agent/issues/403
  - https://github.com/Tendrl/node-agent/issues/431

## Proposed Release Blockers

Issues listed here don't block testing, but QE team thinks we should not release Tendrl with these issues unfixed.

 - https://github.com/Tendrl/api/issues/81
 - https://github.com/Tendrl/api/issues/117
 - https://github.com/Tendrl/node-agent/issues/403
 - https://github.com/Tendrl/node-agent/issues/422
 - https://github.com/Tendrl/api/issues/220

## Issues which should be reopened

Either by mistake or insufficient fix, those closed issues are still valid and should be opened again.

  - ~~https://github.com/Tendrl/api/issues/33~~
  - ~~https://github.com/Tendrl/node-agent/issues/409~~
  - ~~https://github.com/Tendrl/node-agent/issues/88~~

## Important issues in related projects
  - ~~https://github.com/coreos/etcd/issues/7588~~ waiting for newer etcd in CentOS
  - https://github.com/ceph/ceph-ansible/issues/1403 DM Multipath devices incorrectly considered as empty and available for OSD creation
