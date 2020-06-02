La page d'accueil du site provient du fichier `code/ui_home`, la fonction index.

## Formulaire de démo
La fonction index renvoie au fichier `code/ui_create`, la fonction simple_form. Ce formulaire sert au formulaire de démo sur la page d'accueil mais aussi pour les formulaires de création de réelles id (En surchargeant la fonction)

## Décomposition de...
### la fonction de form
Init
```python
def simple_form(request, d):
  """ Create simple identifier code shared by 'Create ID' and 'Demo' pages.
  Takes request and context object, d['prefixes'] should be set before calling.
  Returns dictionary with d['id_gen_result'] of either 'method_not_allowed', 'bad_request', 
  'edit_page' or 'created_identifier: <new_id>'. If process is as expected, also includes 
  a form object containing posted data and any related errors. """
```
Enregistre la méthode HTML si c'est une de celle que l'on souhaite ou redirige vers un 4xx.
```python
  if request.method == "GET":
    REQUEST = request.GET
  elif request.method == "POST":
    REQUEST = request.POST
  else:
    d['id_gen_result'] = 'method_not_allowed' 
    return d 
```
```python
  #selects current_profile based on parameters or profile preferred for prefix type
  d['internal_profile'] = metadata.getProfile('internal')
  if 'current_profile' in REQUEST:
    d['current_profile'] = metadata.getProfile(REQUEST['current_profile'])
    if d['current_profile'] == None:
      d['current_profile'] = metadata.getProfile('erc')
  else:
    if len(d['prefixes']) > 0 and d['prefixes'][0]['prefix'].startswith('doi:'):
      d['current_profile'] = metadata.getProfile('datacite')
    else:
      d['current_profile'] = metadata.getProfile('erc')
```
```python
  if "form_placeholder" not in d: d['form_placeholder'] = None
  if request.method == "GET":
    # Begin ID Creation (empty form)
    
    d['form'] = form_objects.getIdForm(d['current_profile'], d['form_placeholder'], None)
    d['id_gen_result'] = 'edit_page'
  else:
    if "current_profile" not in REQUEST or "shoulder" not in REQUEST:
      d['id_gen_result'] = 'bad_request'
      return d
    d['form'] = form_objects.getIdForm(d['current_profile'], d['form_placeholder'], REQUEST)
    pre_list = [pr['prefix'] for pr in d['prefixes']]
    if not _verifyProperShoulder(request, REQUEST, pre_list): 
      d['id_gen_result'] = 'edit_page'
      return d
    if d['form'].is_valid():
      d = _createSimpleId(d, request, REQUEST)
    else:
      django.contrib.messages.error(request, _validationErr(_("created")))
      d['id_gen_result'] = 'edit_page'
  return d
```

## la création de l'id
```python
def _createSimpleId (d, request, P):
  s = ezid.mintIdentifier(request.POST['shoulder'],
    userauth.getUser(request, returnAnonymous=True),
    uic.assembleUpdateDictionary(request, d['current_profile'],
      { '_target' : P['target'], '_export': 'yes' }))
  if s.startswith("success:"):
    new_id = s.split()[1]
    django.contrib.messages.success(request, _("Identifier Created."))
    d['id_gen_result'] = "created_identifier: "+new_id
  else:
    err = _("Identifier could not be created as submitted") + ": "  + s
    django.contrib.messages.error(request, err)
    d['id_gen_result'] = 'edit_page'
  return d
```

```python
def mintIdentifier (shoulder, user, metadata={}):
  """
  Mints an identifier under the given qualified shoulder, e.g.,
  "doi:10.5060/".  'user' is the requestor and should be an
  authenticated StoreUser object.  'metadata' should be a dictionary
  of element (name, value) pairs.  If an initial target URL is not
  supplied, the identifier is given a self-referential target URL.
  The successful return is a string that includes the canonical,
  qualified form of the new identifier, as in:

    success: ark:/95060/fk35717n0h

  For DOI identifiers, the string also includes the qualified shadow
  ARK, as in:

    success: doi:10.5060/FK35717N0H | ark:/b5060/fk35717n0h

  Unsuccessful returns include the strings:

    error: forbidden
    error: bad request - subreason...
    error: internal server error
    error: concurrency limit exceeded
  """
  tid = uuid.uuid1()
  try:
    log.begin(tid, "mintIdentifier", shoulder, user.username, user.pid,
      user.group.groupname, user.group.pid)
    s = ezidapp.models.getExactShoulderMatch(shoulder)
    if s == None:
      log.badRequest(tid)
      return "error: bad request - no such shoulder"
    if s.isUuid:
      identifier = "uuid:" + str(uuid.uuid1())
    else:
      if s.minter == "":
        log.badRequest(tid)
        return "error: bad request - shoulder does not support minting"
      # Minters always return unqualified ARKs.
      ark = noid_nog.getMinter(s.minter).mintIdentifier()
      if s.isArk:
        identifier = "ark:/" + ark
      elif s.isDoi:
        doi = util.shadow2doi(ark)
        assert util.doi2shadow(doi) == ark, "invalid DOI shadow ARK"
        identifier = "doi:" + doi
      else:
        assert False, "unhandled case"
      assert identifier.startswith(s.prefix),\
        "minted identifier does not match shoulder"
  except Exception, e:
    log.error(tid, e)
    return "error: internal server error" <----------------
  else:
    log.success(tid, identifier)
  return createIdentifier(identifier, user, metadata)
```
