# Ampache Branch Layouts

## The main development repos

    master: version = 'x.x.x-develop'
    develop: version = 'develop'
    edge: version = 'edge'

Master branch version is decided based on what is committed from develop

## Maintenance branches per major version

    release4: version = 'x.x.x-release'
    release5 (on 5.0.0 release)
    releaseX created each major release

## Process

All releases are tagged from the releaseX repos allowing a merge from master when the release is complete and people can stay on that release branch while a release is prepared on master.

Bug fixes for the branches will occur in the release branches and will have point releases tagged from that branch. eg 4.3.1, 4.3.2.

This will allow develop and master to continue on the next milestone without creating a large branch divergence that i've managed to create