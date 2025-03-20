BrokenPipeError
BrokenPipeError: [Errno 32] Broken pipe

Traceback (most recent call last)
File "/workspace/development/frappe-bench/apps/frappe/frappe/email/doctype/notification/notification.py", line 486, in evaluate_alert
                        alert = frappe.get_doc("Notification", alert)
 
                context = get_context(doc)
 
                if alert.condition:
                        if not frappe.safe_eval(alert.condition, None, context):
                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                                return
 
                if event == "Value Change" and not doc.is_new():
                        if not frappe.db.has_column(doc.doctype, alert.value_changed):
                                alert.db_set("enabled", 0)
File "/workspace/development/frappe-bench/apps/frappe/frappe/__init__.py", line 2333, in safe_eval
def safe_eval(code, eval_globals=None, eval_locals=None):
        """A safer `eval`"""
 
        from frappe.utils.safe_exec import safe_eval
 
        return safe_eval(code, eval_globals, eval_locals)
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
 
 
def get_website_settings(key):
        if not hasattr(local, "website_settings"):
                try:
File "/workspace/development/frappe-bench/apps/frappe/frappe/utils/safe_exec.py", line 136, in safe_eval
                eval_globals = {}
 
        eval_globals["__builtins__"] = {}
        eval_globals.update(WHITELISTED_SAFE_EVAL_GLOBALS)
 
        return eval(
        
                compile_restricted(code, filename="<safe_eval>", policy=FrappeTransformer, mode="eval"),
                eval_globals,
                eval_locals,
        )
 
File "<safe_eval>", line 1, in <module>
File "/workspace/development/frappe-bench/apps/frappe/frappe/utils/safe_exec.py", line 537, in _get_attr_for_eval
def _get_attr_for_eval(object, name, default=ARGUMENT_NOT_SET):
        _validate_attribute_read(object, name)
 
        # Use vanilla getattr to raise correct attribute error. Safe exec has been supressing attribute
        # error which is bad for DX/UX in general.
        return getattr(object, name) if default is ARGUMENT_NOT_SET else getattr(object, name, default)
        ^^^^^^^^^^^^^^^^^^^^^
 
 
def _validate_attribute_read(object, name):
        if isinstance(name, str) and (name in UNSAFE_ATTRIBUTES):
                raise SyntaxError(f"{name} is an unsafe attribute")
During handling of the above exception, another exception occurred:
File "/workspace/development/frappe-bench/apps/frappe/frappe/app.py", line 114, in application
                        )
                        frappe.handler.handle()
                        response = frappe.utils.response.build_response("json")
 
                elif request.path.startswith("/api/"):
                        response = frappe.api.handle(request)
                        ^^^^^^^^^^^^^^^^^^^^^^^^^^
 
                elif request.path.startswith("/backups"):
                        response = frappe.utils.response.download_backup(request.path)
 
                elif request.path.startswith("/private/files/"):
File "/workspace/development/frappe-bench/apps/frappe/frappe/api/__init__.py", line 49, in handle
        try:
                endpoint, arguments = API_URL_MAP.bind_to_environ(request.environ).match()
        except NotFound:  # Wrap 404 - backward compatiblity
                raise frappe.DoesNotExistError
 
        data = endpoint(**arguments)
        ^^^^^^^^^^^^^^^^^^^^^
        if isinstance(data, Response):
                return data
 
        if data is not None:
                frappe.response["data"] = data
File "/workspace/development/frappe-bench/apps/frappe/frappe/api/v1.py", line 36, in handle_rpc_call
        import frappe.handler
 
        method = method.split("/")[0]  # for backward compatiblity
 
        frappe.form_dict.cmd = method
        return frappe.handler.handle()
        ^^^^^^^^^^^^^^^^^^^^^^^
 
 
def create_doc(doctype: str):
        data = get_request_form_data()
        data.pop("doctype", None)
File "/workspace/development/frappe-bench/apps/frappe/frappe/handler.py", line 50, in handle
 
        cmd = frappe.local.form_dict.cmd
        data = None
 
        if cmd != "login":
                data = execute_cmd(cmd)
                ^^^^^^^^^^^^^^^^
 
        # data can be an empty string or list which are valid responses
        if data is not None:
                if isinstance(data, Response):
                        # method returns a response object, pass it on
File "/workspace/development/frappe-bench/apps/frappe/frappe/handler.py", line 86, in execute_cmd
 
        if method != run_doc_method:
                is_whitelisted(method)
                is_valid_http_method(method)
 
        return frappe.call(method, **frappe.form_dict)
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
 
 
def run_server_script(server_script):
        response = frappe.get_doc("Server Script", server_script).execute_method()
 
File "/workspace/development/frappe-bench/apps/frappe/frappe/__init__.py", line 1726, in call
        if isinstance(fn, str):
                fn = get_attr(fn)
 
        newargs = get_newargs(fn, kwargs)
 
        return fn(*args, **newargs)
        ^^^^^^^^^^^^^^^^^^^^
 
 
def get_newargs(fn: Callable, kwargs: dict[str, Any]) -> dict[str, Any]:
        """Remove any kwargs that are not supported by the function.
 
File "/workspace/development/frappe-bench/apps/frappe/frappe/utils/typing_validations.py", line 31, in wrapper
                :param kwargs: Function keyword arguments."""
 
                if apply_condition():
                        args, kwargs = transform_parameter_types(func, args, kwargs)
 
                return func(*args, **kwargs)
                ^^^^^^^^^^^^^^^^^^^^^
 
        return wrapper
 
 
def qualified_name(obj) -> str:
File "/workspace/development/frappe-bench/apps/frappe/frappe/desk/form/save.py", line 37, in savedocs
 
        if doc.docstatus.is_submitted():
                if action == "Submit" and doc.meta.queue_in_background and not is_scheduler_inactive():
                        queue_submission(doc, action)
                        return
                doc.submit()
                ^^^^^^^^^^^^
        else:
                doc.save()
 
        # update recent documents
        run_onload(doc)
File "/workspace/development/frappe-bench/apps/frappe/frappe/utils/typing_validations.py", line 31, in wrapper
                :param kwargs: Function keyword arguments."""
 
                if apply_condition():
                        args, kwargs = transform_parameter_types(func, args, kwargs)
 
                return func(*args, **kwargs)
                ^^^^^^^^^^^^^^^^^^^^^
 
        return wrapper
 
 
def qualified_name(obj) -> str:
File "/workspace/development/frappe-bench/apps/frappe/frappe/model/document.py", line 1060, in submit
                self.reload()
 
        @frappe.whitelist()
        def submit(self):
                """Submit the document. Sets `docstatus` = 1, then saves."""
                return self._submit()
                ^^^^^^^^^^^^^^
 
        @frappe.whitelist()
        def cancel(self):
                """Cancel the document. Sets `docstatus` = 2, then saves."""
                return self._cancel()
File "/workspace/development/frappe-bench/apps/frappe/frappe/model/document.py", line 1043, in _submit
                                _evaluate_alert(alert)
 
        def _submit(self):
                """Submit the document. Sets `docstatus` = 1, then saves."""
                self.docstatus = DocStatus.submitted()
                return self.save()
                ^^^^^^^^^^^
 
        def _cancel(self):
                """Cancel the document. Sets `docstatus` = 2, then saves."""
                self.docstatus = DocStatus.cancelled()
                return self.save()
File "/workspace/development/frappe-bench/apps/frappe/frappe/model/document.py", line 342, in save
                if self.creation and self.is_locked:
                        raise frappe.DocumentLockedError
 
        def save(self, *args, **kwargs):
                """Wrapper for _save"""
                return self._save(*args, **kwargs)
                ^^^^^^^^^^^^^^^^^^^^^^^^^^^
 
        def _save(self, ignore_permissions=None, ignore_version=None) -> "Document":
                """Save the current document in the database in the **DocType**'s table or
                `tabSingles` (for single types).
 
File "/workspace/development/frappe-bench/apps/frappe/frappe/model/document.py", line 395, in _save
                        self.update_single(self.get_valid_dict())
                else:
                        self.db_update()
 
                self.update_children()
                self.run_post_save_methods()
                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
 
                # clear unsaved flag
                if hasattr(self, "__unsaved"):
                        delattr(self, "__unsaved")
 
File "/workspace/development/frappe-bench/apps/frappe/frappe/model/document.py", line 1143, in run_post_save_methods
 
                if self._action == "save":
                        self.run_method("on_update")
                elif self._action == "submit":
                        self.run_method("on_update")
                        self.run_method("on_submit")
                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                elif self._action == "cancel":
                        self.run_method("on_cancel")
                        self.check_no_back_links_exist()
                elif self._action == "update_after_submit":
                        self.run_method("on_update_after_submit")
File "/workspace/development/frappe-bench/apps/frappe/frappe/model/document.py", line 976, in run_method
                                return method_object(*args, **kwargs)
 
                fn.__name__ = str(method)
                out = Document.hook(fn)(self, *args, **kwargs)
 
                self.run_notifications(method)
                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                run_webhooks(self, method)
                run_server_script_for_doc_event(self, method)
 
                return out
 
File "/workspace/development/frappe-bench/apps/frappe/frappe/model/document.py", line 1036, in run_notifications
                        event_map["on_change"] = "Value Change"
 
                for alert in self.flags.notifications:
                        event = event_map.get(method, None)
                        if event and alert.event == event:
                                _evaluate_alert(alert)
                                ^^^^^^^^^^^^^^^^^^^^^^
                        elif alert.event == "Method" and method == alert.method:
                                _evaluate_alert(alert)
 
        def _submit(self):
                """Submit the document. Sets `docstatus` = 1, then saves."""
File "/workspace/development/frappe-bench/apps/frappe/frappe/model/document.py", line 1019, in _evaluate_alert
 
                def _evaluate_alert(alert):
                        if alert.name in self.flags.notifications_executed:
                                return
 
                        evaluate_alert(self, alert.name, alert.event)
                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                        self.flags.notifications_executed.append(alert.name)
 
                event_map = {
                        "on_update": "Save",
                        "after_insert": "New",
File "/workspace/development/frappe-bench/apps/frappe/frappe/email/doctype/notification/notification.py", line 518, in evaluate_alert
        except Exception as e:
                title = str(e)
                message = frappe.get_traceback(with_context=True)
                frappe.log_error(title=title, message=message)
                msg = f"<details><summary>{title}</summary>{message}</details>"
                frappe.throw(msg, title=_("Error in Notification"))
                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
 
 
def get_context(doc):
        Frappe = namedtuple("frappe", ["utils"])
        return {
File "/workspace/development/frappe-bench/apps/frappe/frappe/__init__.py", line 603, in throw
        :param is_minimizable: [optional] Allow users to minimize the modal
        :param wide: [optional] Show wide modal
        :param as_list: [optional] If `msg` is a list, render as un-ordered list.
        :param primary_action: [optional] Bind a primary server/client side action.
        """
        msgprint(
        ^
                msg,
                raise_exception=exc,
                title=title,
                indicator="red",
                is_minimizable=is_minimizable,
File "/workspace/development/frappe-bench/apps/frappe/frappe/__init__.py", line 568, in msgprint
 
        if realtime:
                publish_realtime(event="msgprint", message=out)
        else:
                message_log.append(out)
        _raise_exception()
        ^^^^^^^^^^^^^^^^^^
 
 
def clear_messages():
        local.message_log = []
 
File "/workspace/development/frappe-bench/apps/frappe/frappe/__init__.py", line 519, in _raise_exception
                                exc = raise_exception(msg)
                        else:
                                exc = ValidationError(msg)
                        if out.__frappe_exc_id:
                                exc.__frappe_exc_id = out.__frappe_exc_id
                        raise exc
                        ^^^^^^^^^
 
        if flags.mute_messages:
                _raise_exception()
                return
 
During handling of the above exception, another exception occurred:
File "/workspace/development/frappe-bench/apps/frappe/frappe/middlewares.py", line 16, in __call__
 
 
class StaticDataMiddleware(SharedDataMiddleware):
        def __call__(self, environ, start_response):
                self.environ = environ
                return super().__call__(environ, start_response)
                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
 
        def get_directory_loader(self, directory):
                def loader(path):
                        site = get_site_name(frappe.app._site or self.environ.get("HTTP_HOST"))
                        path = os.path.join(directory, site, "public", "files", cstr(path))
File "/workspace/development/frappe-bench/env/lib/python3.11/site-packages/werkzeug/middleware/shared_data.py", line 250, in __call__
 
                if file_loader is not None:
                    break
 
        if file_loader is None or not self.is_allowed(real_filename):  # type: ignore
            return self.app(environ, start_response)
                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
 
        guessed_type = mimetypes.guess_type(real_filename)  # type: ignore
        mime_type = get_content_type(guessed_type[0] or self.fallback_mimetype, "utf-8")
        f, mtime, file_size = file_loader()
 
File "/workspace/development/frappe-bench/env/lib/python3.11/site-packages/werkzeug/middleware/shared_data.py", line 250, in __call__
 
                if file_loader is not None:
                    break
 
        if file_loader is None or not self.is_allowed(real_filename):  # type: ignore
            return self.app(environ, start_response)
                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
 
        guessed_type = mimetypes.guess_type(real_filename)  # type: ignore
        mime_type = get_content_type(guessed_type[0] or self.fallback_mimetype, "utf-8")
        f, mtime, file_size = file_loader()
 
File "/workspace/development/frappe-bench/apps/frappe/frappe/app.py", line 79, in application
        This is done to reduce response time by deferring expensive tasks."""
 
        @functools.wraps(app)
        def application(environ, start_response):
                return ClosingIterator(
                        app(environ, start_response),
                        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                        (
                                frappe.rate_limiter.update,
                                frappe.recorder.dump,
                                frappe.request.after_response.run,
                                frappe.destroy,
File "/workspace/development/frappe-bench/env/lib/python3.11/site-packages/werkzeug/wrappers/request.py", line 190, in application
        @functools.wraps(f)
        def application(*args: t.Any) -> cabc.Iterable[bytes]:
            request = cls(args[-2])
            with request:
                try:
                    resp = f(*args[:-2] + (request,))
                           ^^^^^^^^^^^^^^^^^^^^^^^^^^
                except HTTPException as e:
                    resp = t.cast("WSGIApplication", e.get_response(args[-2]))
                return resp(*args[-2:])
 
        return t.cast("WSGIApplication", application)
File "/workspace/development/frappe-bench/apps/frappe/frappe/app.py", line 132, in application
 
        except HTTPException as e:
                return e
 
        except Exception as e:
                response = handle_exception(e)
                ^^^^^^^^^^^^^^^^^^^
 
        else:
                rollback = sync_database(rollback)
 
        finally:
File "/workspace/development/frappe-bench/apps/frappe/frappe/app.py", line 334, in handle_exception
                frappe.session.user = "Guest"
 
        if respond_as_json:
                # handle ajax responses first
                # if the request is ajax, send back the trace or error message
                response = frappe.utils.response.report_error(http_status_code)
                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
 
        elif isinstance(e, frappe.SessionStopped):
                response = frappe.utils.response.handle_session_stopped()
 
        elif (
File "/workspace/development/frappe-bench/apps/frappe/frappe/utils/response.py", line 48, in report_error
        exc_type, exc_value, _ = sys.exc_info()
 
        match get_api_version():
                case ApiVersion.V1:
                        if allow_traceback:
                                frappe.errprint(traceback)
                                ^^^^^^^^^^^^^^^^^^^^^^^^^^
                                frappe.response.exception = traceback.splitlines()[-1]
                        frappe.response["exc_type"] = exc_type.__name__
                case ApiVersion.V2:
                        error_log = {"type": exc_type.__name__}
                        if allow_traceback:
File "/workspace/development/frappe-bench/apps/frappe/frappe/__init__.py", line 451, in errprint
        """Log error. This is sent back as `exc` in response.
 
        :param msg: Message."""
        msg = as_unicode(msg)
        if not request or ("cmd" not in local.form_dict) or conf.developer_mode:
                print(msg)
                ^^^^^^^^^^
 
        error_log.append({"exc": msg})
 
 
def print_sql(enable: bool = True) -> None:
BrokenPipeError: [Errno 32] Broken pipe
This is the Copy/Paste friendly version of the traceback.

Traceback (most recent call last):
  File "/workspace/development/frappe-bench/apps/frappe/frappe/email/doctype/notification/notification.py", line 486, in evaluate_alert
    if not frappe.safe_eval(alert.condition, None, context):
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/workspace/development/frappe-bench/apps/frappe/frappe/__init__.py", line 2333, in safe_eval
    return safe_eval(code, eval_globals, eval_locals)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/workspace/development/frappe-bench/apps/frappe/frappe/utils/safe_exec.py", line 136, in safe_eval
    return eval(
           ^^^^^
  File "<safe_eval>", line 1, in <module>
  File "/workspace/development/frappe-bench/apps/frappe/frappe/utils/safe_exec.py", line 537, in _get_attr_for_eval
    return getattr(object, name) if default is ARGUMENT_NOT_SET else getattr(object, name, default)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AttributeError: 'PatientEncounter' object has no attribute 'referring_practitioner'

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/workspace/development/frappe-bench/apps/frappe/frappe/app.py", line 114, in application
    response = frappe.api.handle(request)
               ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/workspace/development/frappe-bench/apps/frappe/frappe/api/__init__.py", line 49, in handle
    data = endpoint(**arguments)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/workspace/development/frappe-bench/apps/frappe/frappe/api/v1.py", line 36, in handle_rpc_call
    return frappe.handler.handle()
           ^^^^^^^^^^^^^^^^^^^^^^^
  File "/workspace/development/frappe-bench/apps/frappe/frappe/handler.py", line 50, in handle
    data = execute_cmd(cmd)
           ^^^^^^^^^^^^^^^^
  File "/workspace/development/frappe-bench/apps/frappe/frappe/handler.py", line 86, in execute_cmd
    return frappe.call(method, **frappe.form_dict)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/workspace/development/frappe-bench/apps/frappe/frappe/__init__.py", line 1726, in call
    return fn(*args, **newargs)
           ^^^^^^^^^^^^^^^^^^^^
  File "/workspace/development/frappe-bench/apps/frappe/frappe/utils/typing_validations.py", line 31, in wrapper
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/workspace/development/frappe-bench/apps/frappe/frappe/desk/form/save.py", line 37, in savedocs
    doc.submit()
  File "/workspace/development/frappe-bench/apps/frappe/frappe/utils/typing_validations.py", line 31, in wrapper
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/workspace/development/frappe-bench/apps/frappe/frappe/model/document.py", line 1060, in submit
    return self._submit()
           ^^^^^^^^^^^^^^
  File "/workspace/development/frappe-bench/apps/frappe/frappe/model/document.py", line 1043, in _submit
    return self.save()
           ^^^^^^^^^^^
  File "/workspace/development/frappe-bench/apps/frappe/frappe/model/document.py", line 342, in save
    return self._save(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/workspace/development/frappe-bench/apps/frappe/frappe/model/document.py", line 395, in _save
    self.run_post_save_methods()
  File "/workspace/development/frappe-bench/apps/frappe/frappe/model/document.py", line 1143, in run_post_save_methods
    self.run_method("on_submit")
  File "/workspace/development/frappe-bench/apps/frappe/frappe/model/document.py", line 976, in run_method
    self.run_notifications(method)
  File "/workspace/development/frappe-bench/apps/frappe/frappe/model/document.py", line 1036, in run_notifications
    _evaluate_alert(alert)
  File "/workspace/development/frappe-bench/apps/frappe/frappe/model/document.py", line 1019, in _evaluate_alert
    evaluate_alert(self, alert.name, alert.event)
  File "/workspace/development/frappe-bench/apps/frappe/frappe/email/doctype/notification/notification.py", line 518, in evaluate_alert
    frappe.throw(msg, title=_("Error in Notification"))
  File "/workspace/development/frappe-bench/apps/frappe/frappe/__init__.py", line 603, in throw
    msgprint(
  File "/workspace/development/frappe-bench/apps/frappe/frappe/__init__.py", line 568, in msgprint
    _raise_exception()
  File "/workspace/development/frappe-bench/apps/frappe/frappe/__init__.py", line 519, in _raise_exception
    raise exc
frappe.exceptions.ValidationError: <details><summary>'PatientEncounter' object has no attribute 'referring_practitioner'</summary>Traceback with variables (most recent call last):
  File "apps/frappe/frappe/email/doctype/notification/notification.py", line 486, in evaluate_alert
    if not frappe.safe_eval(alert.condition, None, context):
      doc = <PatientEncounter: HLC-ENC-2025-00055 docstatus=1>
      alert = <SinchWhatsAppNotification: New Referral>
      event = 'Submit'
      TemplateError = <class 'jinja2.exceptions.TemplateError'>
      context = {'doc': <PatientEncounter: HLC-ENC-2025-00055 docstatus=1>, 'nowdate': <function nowdate at 0x7f596b4c27a0>, 'frappe': frappe(utils={'DATE_FORMAT': '%Y-%m-%d', 'TIME_FORMAT': '%H:%M:%S.%f', 'DATETIME_FORMAT': '%Y-%m-%d %H:%M:%S.%f', 'is_invalid_date_string': <function is_invalid_date_string at 0x7f596b4c16c0>, 'getdate': <function getdate at 0x7f596b4c1800>, 'get_datetime': <function get_datetime at 0x7f596b4c1760>, 'get_timedelta': <function get_timedelta at 0x7f596b4c18a0>, 'to_timedelta': <function to_timedelta at 0x7f596b4c1940>, 'add_to_date': <function add_to_date at 0x7f596b4c1c60>, 'add_days': <function add_days at 0x7f596b4c1d00>, 'add_months': <function add_months at 0x7f596b4c1da0>, 'add_years': <function add_years at 0x7f596b4c1e40>, 'date_diff': <function date_diff at 0x7f596b4c1ee0>, 'month_diff': <function month_diff at 0x7f596b4c2020>, 'time_diff': <function time_diff at 0x7f596b4c20c0>, 'time_diff_in_seconds': <function time_diff_in_seconds at 0x7f596b4c2160>, 'time_di...
      e = AttributeError("'PatientEncounter' object has no attribute 'referring_practitioner'")
      title = "'PatientEncounter' object has no attribute 'referring_practitioner'"
  File "apps/frappe/frappe/__init__.py", line 2333, in safe_eval
    return safe_eval(code, eval_globals, eval_locals)
      code = "doc.referring_practitioner and doc.referral_status == 'New Referral'"
      eval_globals = None
      eval_locals = {'doc': <PatientEncounter: HLC-ENC-2025-00055 docstatus=1>, 'nowdate': <function nowdate at 0x7f596b4c27a0>, 'frappe': frappe(utils={'DATE_FORMAT': '%Y-%m-%d', 'TIME_FORMAT': '%H:%M:%S.%f', 'DATETIME_FORMAT': '%Y-%m-%d %H:%M:%S.%f', 'is_invalid_date_string': <function is_invalid_date_string at 0x7f596b4c16c0>, 'getdate': <function getdate at 0x7f596b4c1800>, 'get_datetime': <function get_datetime at 0x7f596b4c1760>, 'get_timedelta': <function get_timedelta at 0x7f596b4c18a0>, 'to_timedelta': <function to_timedelta at 0x7f596b4c1940>, 'add_to_date': <function add_to_date at 0x7f596b4c1c60>, 'add_days': <function add_days at 0x7f596b4c1d00>, 'add_months': <function add_months at 0x7f596b4c1da0>, 'add_years': <function add_years at 0x7f596b4c1e40>, 'date_diff': <function date_diff at 0x7f596b4c1ee0>, 'month_diff': <function month_diff at 0x7f596b4c2020>, 'time_diff': <function time_diff at 0x7f596b4c20c0>, 'time_diff_in_seconds': <function time_diff_in_seconds at 0x7f596b4c2160>, 'time_di...
      safe_eval = <function safe_eval at 0x7f5967eb9440>
  File "apps/frappe/frappe/utils/safe_exec.py", line 136, in safe_eval
    return eval(
      code = "doc.referring_practitioner and doc.referral_status == 'New Referral'"
      eval_globals = {'__builtins__': {}, 'int': <class 'int'>, 'float': <class 'float'>, 'long': <class 'int'>, 'round': <built-in function round>, '_getattr_': <function _get_attr_for_eval at 0x7f5967eba200>, '_getitem_': <function _getitem at 0x7f5967eba0c0>, '_getiter_': <built-in function iter>, '_iter_unpack_sequence_': <function guarded_iter_unpack_sequence at 0x7f5967e88ea0>}
      eval_locals = {'doc': <PatientEncounter: HLC-ENC-2025-00055 docstatus=1>, 'nowdate': <function nowdate at 0x7f596b4c27a0>, 'frappe': frappe(utils={'DATE_FORMAT': '%Y-%m-%d', 'TIME_FORMAT': '%H:%M:%S.%f', 'DATETIME_FORMAT': '%Y-%m-%d %H:%M:%S.%f', 'is_invalid_date_string': <function is_invalid_date_string at 0x7f596b4c16c0>, 'getdate': <function getdate at 0x7f596b4c1800>, 'get_datetime': <function get_datetime at 0x7f596b4c1760>, 'get_timedelta': <function get_timedelta at 0x7f596b4c18a0>, 'to_timedelta': <function to_timedelta at 0x7f596b4c1940>, 'add_to_date': <function add_to_date at 0x7f596b4c1c60>, 'add_days': <function add_days at 0x7f596b4c1d00>, 'add_months': <function add_months at 0x7f596b4c1da0>, 'add_years': <function add_years at 0x7f596b4c1e40>, 'date_diff': <function date_diff at 0x7f596b4c1ee0>, 'month_diff': <function month_diff at 0x7f596b4c2020>, 'time_diff': <function time_diff at 0x7f596b4c20c0>, 'time_diff_in_seconds': <function time_diff_in_seconds at 0x7f596b4c2160>, 'time_di...
      unicodedata = <module 'unicodedata' from '/home/frappe/.pyenv/versions/3.11.6/lib/python3.11/lib-dynload/unicodedata.cpython-311-x86_64-linux-gnu.so'>
  File "<safe_eval>", line 1, in <module>
      doc = <PatientEncounter: HLC-ENC-2025-00055 docstatus=1>
      nowdate = <function nowdate at 0x7f596b4c27a0>
      frappe = frappe(utils={'DATE_FORMAT': '%Y-%m-%d', 'TIME_FORMAT': '%H:%M:%S.%f', 'DATETIME_FORMAT': '%Y-%m-%d %H:%M:%S.%f', 'is_invalid_date_string': <function is_invalid_date_string at 0x7f596b4c16c0>, 'getdate': <function getdate at 0x7f596b4c1800>, 'get_datetime': <function get_datetime at 0x7f596b4c1760>, 'get_timedelta': <function get_timedelta at 0x7f596b4c18a0>, 'to_timedelta': <function to_timedelta at 0x7f596b4c1940>, 'add_to_date': <function add_to_date at 0x7f596b4c1c60>, 'add_days': <function add_days at 0x7f596b4c1d00>, 'add_months': <function add_months at 0x7f596b4c1da0>, 'add_years': <function add_years at 0x7f596b4c1e40>, 'date_diff': <function date_diff at 0x7f596b4c1ee0>, 'month_diff': <function month_diff at 0x7f596b4c2020>, 'time_diff': <function time_diff at 0x7f596b4c20c0>, 'time_diff_in_seconds': <function time_diff_in_seconds at 0x7f596b4c2160>, 'time_diff_in_hours': <function time_diff_in_hours at 0x7f596b4c2200>, 'now_datetime': <function now_datetime at 0x7f596b4c22a0...
  File "apps/frappe/frappe/utils/safe_exec.py", line 537, in _get_attr_for_eval
    return getattr(object, name) if default is ARGUMENT_NOT_SET else getattr(object, name, default)
      object = <PatientEncounter: HLC-ENC-2025-00055 docstatus=1>
      name = 'referring_practitioner'
      default = <exception while printing> Traceback (most recent call last):
          File "env/lib/python3.11/site-packages/traceback_with_variables/core.py", line 222, in _to_cropped_str
            raw = print_(obj)
                  ^^^^^^^^^^^
          File "apps/frappe/frappe/utils/__init__.py", line 328, in dict_printer
            if key in v:
               ^^^^^^^^
        TypeError: argument of type 'object' is not iterable
        
builtins.AttributeError: 'PatientEncounter' object has no attribute 'referring_practitioner'</details>

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
  File "/workspace/development/frappe-bench/apps/frappe/frappe/middlewares.py", line 16, in __call__
    return super().__call__(environ, start_response)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/workspace/development/frappe-bench/env/lib/python3.11/site-packages/werkzeug/middleware/shared_data.py", line 250, in __call__
    return self.app(environ, start_response)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/workspace/development/frappe-bench/env/lib/python3.11/site-packages/werkzeug/middleware/shared_data.py", line 250, in __call__
    return self.app(environ, start_response)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/workspace/development/frappe-bench/apps/frappe/frappe/app.py", line 79, in application
    app(environ, start_response),
  File "/workspace/development/frappe-bench/env/lib/python3.11/site-packages/werkzeug/wrappers/request.py", line 190, in application
    resp = f(*args[:-2] + (request,))
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/workspace/development/frappe-bench/apps/frappe/frappe/app.py", line 132, in application
    response = handle_exception(e)
               ^^^^^^^^^^^^^^^^^^^
  File "/workspace/development/frappe-bench/apps/frappe/frappe/app.py", line 334, in handle_exception
    response = frappe.utils.response.report_error(http_status_code)
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/workspace/development/frappe-bench/apps/frappe/frappe/utils/response.py", line 48, in report_error
    frappe.errprint(traceback)
  File "/workspace/development/frappe-bench/apps/frappe/frappe/__init__.py", line 451, in errprint
    print(msg)
BrokenPipeError: [Errno 32] Broken pipe

The debugger caught an exception in your WSGI application. You can now look at the traceback which led to the error. If you enable JavaScript you can also use additional features such as code execution (if the evalex feature is enabled), automatic pasting of the exceptions and much more.
Brought to you by DON'T PANIC, your friendly Werkzeug powered traceback interpreter.
Console Locked
The console is locked and needs to be unlocked by entering the PIN. You can find the PIN printed out on the standard output of your shell that runs the server.

