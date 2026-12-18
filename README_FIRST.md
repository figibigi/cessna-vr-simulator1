# Cessna VR – Unity Starter Kit

This is a **starter source kit**, not a finished game or installable APK.
It contains the first gameplay scripts and a setup plan for a Meta Quest 3S
Unity project. A desktop computer with Unity is required to assemble, test,
and build the Quest application.

## Recommended project setup
- Unity 6 LTS (or a compatible Unity 2022.3 LTS project)
- Android Build Support (SDK, NDK, OpenJDK)
- XR Plug-in Management
- OpenXR Plugin
- XR Interaction Toolkit
- TextMeshPro
- URP (Universal Render Pipeline), configured conservatively for standalone VR

Create a new 3D URP project, then import these scripts into `Assets/CessnaVR/Scripts`.
Install the packages above through Unity Package Manager. In Project Settings:
1. Switch the platform to Android.
2. Enable OpenXR for Android.
3. Enable the Meta Quest feature group / controller profile supported by your
   installed OpenXR package.
4. Set the minimum API level according to the current Meta Quest developer
   documentation and the installed Unity version.
5. Use single-pass/multiview stereo where supported.
6. Test on-device early; Quest 3S has a standalone mobile GPU budget.

## Scene assembly (first prototype)
1. Create a cockpit root and a pilot camera rig using XR Origin (Action-based).
2. Add a Rigidbody to the aircraft root. Start with mass 1100 kg and freeze
   unwanted root rotation only if your chosen flight model needs it.
3. Add `CessnaFlightModel` to the aircraft root and assign the Rigidbody.
4. Create normalized control values (pitch, roll, rudder, throttle, mixture,
   flaps). Connect physical VR controls to `AircraftControls`.
5. Add XR Grab Interactables to yoke/lever handles. Configure colliders and
   Rigidbody settings according to XR Interaction Toolkit guidance.
6. Add `CockpitLever` to each lever and assign its XRGrabInteractable and
   movement axis. Connect its `NormalizedValueChanged` event to the matching
   `AircraftControls` setter.
7. Add `BasicATCController` and `TutorialFlow` to a scene manager object.
8. Build a simple runway and ground first. Add art and high-detail cockpit
   meshes only after interaction and performance tests work.

## Important scope notes
- The flight model is deliberately an **educational prototype**, not a
  validated Cessna 172 aerodynamic model or a certified training device.
- ATC is a scripted practice system, not live air traffic control.
- Airport layouts, frequencies, procedures, charts, and navigation data must
  be checked against current official aviation publications before use.
- Do not use this prototype for real-world flight decisions or training sign-off.
- Use licensed, public-domain, or self-created cockpit reference imagery and
  3D assets. Do not assume a photograph is free to reuse just because it is online.

## First milestone / acceptance test
- Enter VR and see a cockpit at a comfortable seated scale.
- Grab and move the yoke and levers.
- See instrument values respond.
- Apply throttle and observe a basic ground/flight response.
- Complete the scripted tutorial and one scripted ATC exchange.
