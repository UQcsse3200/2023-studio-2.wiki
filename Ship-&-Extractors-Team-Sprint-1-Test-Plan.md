# Extractors
# Resource Enum
This is a very simple enum, does not need testing directly however its use will be tested in the production component indirectly.

# Production Component
The production component is going to need unit testing. We need to verify that it produces the correct amount of its appropriate resource, and sends them to the global state. As such the tests will need to have control over time (likely using mockito) and ensure various rates of time passage (inconsistent, long term, etc) produce the correct amounts of resource.

# Ship

# UI
This is something that doesnt have a ton of mechanical 