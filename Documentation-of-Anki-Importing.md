Lingo:
* the _source_ is the new "thing" you want to import
* the _destination_ is the local collection

Compatibility of note type is calculated by names of fields + names of card types (templates), defined by `models.scmhash(the_model)`


`_uniquifyNote(self, note: [??, GUID, MID, MOD]) -> bool`
* returns: `bool` indicating whether should be added
* side effects:
  * adds to `self._ignoredGuids` whether it should be ignored (⇒ return value False)
    * if False and not in `self._ignoredGuids` ⇒ it's already contained
  * updates mid of argument note


`_did`:
* used in importCards


`_mid(self, srcMid: int) -> int`
* returns: `int` indicating which new mid the srcMid maps to
* side effects:
  * `self._modelMap` is used as LUT for memoizing
  *  modifies the "model" srcMid maps to (updates it)
  * creates "%s copy" modelsjjjjj