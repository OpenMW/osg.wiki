Technical page for tracking the status of the changes introduced in the fork in hopes to update it to 3.6.4 in future.

**Present upstream or was cherry-picked from there**
* getGLExtensionFuncPtr: support gl4es wrapper on Android.
* Explicit signed char declarations for portability.
* added dxtc support in Image::getColor...
* Add compatibility for type 1 (uncompressed colour-mapped) targa files
* Reversed the order of some sizedInternalFormats enum entries...
* Add CMake options to control which osgPlugins/ are built
* Add CMake option to not build deprecated serializers
* Fix collada build error
* OcclusionQueryNode: do not retrieve the query result before it's available
* Fixed warning
* Check for presence of occlusion query extension
* osgParticle: override vector interpolations in LinearInterpolator
* osgParticle: avoid unnecessary Matrixf <-> Matrixd conversions
* Remove dynamic_cast in Drawable::UpdateCallback::run
* Remove dynamic_cast in osgFX::Technique...
* Remove dynamic_casts in osgParticle
* Remove dynamic_cast in TransformVisitor
* Add OSG_USE_FLOAT_QUAT option for single precision quaternions -- off by default

**Redundant**
* Fix invisible stats graph due to the node being culled -- the commit that breaks it is only present in its own branch and not the main branch.
* Disable ffmpeg plugin -- most likely
* Fix bug in osgFX::Effect introduced by 94dc5b1  -- same commit
* Build with Qt4 by default, if available, rather than Qt5 -- redundant since there's no osgqt in 3.6
* Remove thread affinity setting in ViewerBase -- 3.6 feature that works around the issue is used now from the side of OpenMW

**Uncertain**
* Don't mess with the cmake defaults for build postfixes + Added back "d" postfix for debug builds -- I dunno if it's that important

**Potentially useful**
* Disable COMPILE_WITH_SHADOW_OCCLUSION_CULLING by default -- rejected as a part of mp3butcher's changes, but could still be useful
* Extended checks for COMPILE_WITH_SHADOW_OCCLUSION_CULLING -- same
* Remove dynamic_cast's in UpdateVisitor::apply(Drawable&) -- it's that same old "backwards compatibility breaking" commit
* Added virtual method Node::isOccluderNode -- adapted commit is only present in master and not OpenSceneGraph-3.6 branch
* Float quat/matrix/plane usage -- obviously can't be upstreamed
* osgParticle: dynamically allocate _particles -- nothing happened with it so far