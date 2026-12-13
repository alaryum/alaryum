# Alperen Şahin

I study mathematics and physics at Boğaziçi University. In my day-to-day work, I review AI-generated patches in large codebases, write my own solutions and build regression tests. Here are a few problems from my personal projects and research that I can share publicly.

## [QUAD](https://github.com/alaryum/quad-runtime) · Python and SQLite

I built QUAD to coordinate AI agents on research tasks. When a worker drops out, QUAD has to decide which work another agent can pick up and which requests may already have gone through.

The [offline demo](https://github.com/alaryum/quad-runtime#try-a-restart) takes one task through a restart, a change of worker and a replay of the event log. You can run it without an API key.

[Follow a task through the code](https://github.com/alaryum/quad-runtime/blob/main/docs/architecture.md) · [Standalone queue example](https://github.com/alaryum/quad-queue)

One bug surfaced on Windows in CI. QUAD rejected a valid backup because Windows shortened the name of its parent folder. [The fix and regression tests](https://github.com/alaryum/quad-runtime/commit/a33542e172146e1b4bd1111f2b9a9e8c1f0bfb41) show how the same check now handles both reply storage and backup recovery.

## [Multi-Head MLP-Mixer](https://github.com/alaryum/Multi-Head-MLP-Mixer) · WIAS Berlin

At WIAS I built a PyTorch model that learns a solution in seven stages. A checkpoint could load successfully and still change the prediction. Seven scale factors were missing from the saved state. The fix is one line, and the regression test checks the whole prediction after reload.

[See the change](https://github.com/alaryum/Multi-Head-MLP-Mixer/commit/081d8bff32254b9cec74cb1315eeb4347b9dd125) · [Reproduce the issue](https://github.com/alaryum/Multi-Head-MLP-Mixer/blob/main/check_reload.py) · [Regression tests](https://github.com/alaryum/Multi-Head-MLP-Mixer/blob/main/tests/test_checkpoint.py)

## [Earthquake Diffusion Model](https://github.com/alaryum/Earthquake-Diffusion-Model) · Kandilli Observatory

I built a model that generates seismic signals from event details such as depth and magnitude. We used the synthetic signals to expand the training set by 70%. The public example runs on generated inputs so the observatory's recordings stay private.

[Signal processing code](https://github.com/alaryum/Earthquake-Diffusion-Model/blob/main/conditioning.py) · [Tests for data alignment](https://github.com/alaryum/Earthquake-Diffusion-Model/blob/main/tests/test_conditioning.py)

---

[Optimizer experiments](https://github.com/alaryum/Natural-Gradient-Descent-for-PINN-training) · [Steam ratings](https://github.com/alaryum/Game-Ratings-Prediction) · [LinkedIn](https://www.linkedin.com/in/alaryum/)
