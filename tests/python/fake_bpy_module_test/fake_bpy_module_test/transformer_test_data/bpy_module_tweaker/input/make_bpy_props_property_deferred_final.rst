.. module:: bpy.props

.. class:: _PropertyDeferred

   Intermediate storage for properties before registration.

   .. attribute:: function

      The property registration function.

      :type: Callable

   .. data:: keywords

      The keyword arguments passed to the property registration function (read-only).

      :type: dict
