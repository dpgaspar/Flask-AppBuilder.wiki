Few days ago I was in the need to allow people to edit some records online, with constraints. I want users to be able to modify some fields of a record, locking the others to read-only.
FAB relies on WTForms to manage record editing. After a bit of surfing I've found that a plugin exists for WTForms, named WTForms-Components, which allows, among other things, to make some form fields read-only.
So far so good, the issue was: how to inject the Components code into FAB form wrappers? It turned out, it was a really trivial code, once you have read the source and understood where to hack. 

This is a simple example:
```python
#for reference, here is the full supplier delivery model
#exposed on the form. 
#The id is hidden by default (see FAB docs),
#'delivery_time' is editable,
#all the remaining fields are shown as read-only

from flask.ext.appbuilder import Model
from sqlalchemy import Column, Integer, String

class suppDelivery(Model):
id = Column(Integer, primary_key=True)
supp_code = Column(String)
description = Column(String)
delivery_time = Column(Integer)
	
from flask.ext.appbuilder.widgets import FormWidget
#you need to pip install WTForms-Components for this:
from wtforms_components import read_only

class SuppDeliveryForm(FormWidget):
  '''
  a form to edit delivery times for each supplier,
  without chaging any info from suppliers identity
  '''
def __init__(self, **kwargs):
	super(SuppDeliveryForm, self).__init__(**kwargs)
	read_only(kwargs['form'].supp_code)
	read_only(kwargs['form'].description)
```

The GIST for the previous code is [here](https://gist.github.com/absinthetized/f1dd3743006095268db5)
