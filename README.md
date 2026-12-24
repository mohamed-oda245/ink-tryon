# Tattoo try-on on a 3D body

A browser page that puts a tattoo design on a 3D body: tap the body to place the design, drag to move it, and see it from any angle. It is the 3D counterpart of the photographed try-on, for the case where a studio has no good photo of the customer's arm.

## What it is

- `index.html`: the page, the placement interaction and the lighting.
- `body.glb`: the 3D body model, committed so the page needs no download at run time.
- three.js is loaded by the page; the design is placed on the surface where you tap.

## What is simulated

- The body model is a generic model, not a scan of a customer.
- The designs are sample designs. Nothing here is a studio's catalogue.
- No size calibration: unlike the photographed version, this does not measure the person.

## What it is not

- Not connected to any booking or payment system.
- No tests.
- Does not export a print-ready file.

Demo build by the5vs. Not a client deliverable.

This is the live tattoo try-on. `ink-photo` is the earlier photographed version and is archived.
