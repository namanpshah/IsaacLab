Fixed
^^^^^

* Fixed :class:`~isaaclab_newton.sim.views.NewtonSiteFrameView` ordering sites by clone-plan world prototype instead
  of world index when environments use different prototypes (e.g. a :class:`~isaaclab.sim.MultiAssetSpawnerCfg`).
  Cameras and renderers pair view index ``i`` with world ``i``, so fixed and body-mounted cameras rendered and
  reported another environment's frame.
