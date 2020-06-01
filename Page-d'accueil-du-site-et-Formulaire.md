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
