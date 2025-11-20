# Testing Guide

I use Jest + React Testing Library.


Key points:

1. IntersectionObserver is mocked in jest.setup.ts

2. history.pushState is spied to test URL updates

3. window.location.search cannot be redefined directly
