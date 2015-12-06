Firstly turn on the metaworks.js debug mode in the chrome debugger:

    mw3.debugMode=true


Check whether the object returned from the server has _face_ property:

    __className: "abc.Class"
    _face_: Object
      __className: "abc.face.FaceClass"
    ...

If there are no _face_ property debug on MetaworksConverter.java and Find Usages on "_face_"

If there _face_ property exists, but the value of that is not property, then check your Face class's implementation (especially setValueToFace()).

    