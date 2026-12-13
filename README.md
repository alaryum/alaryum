# Alperen Şahin

I study mathematics and physics at Boğaziçi University. My recent work involves reviewing AI-generated code, writing reference fixes and testing changes in large repositories. That work is confidential, so the examples below come from my own projects and research.

## [QUAD Queue](https://github.com/alaryum/quad-queue) · Python and SQLite

A worker sends a request, then crashes before it records the result. If the next worker blindly retries, the request may run twice.

I separated the delivery logic from QUAD, my project for coordinating AI agents. You can reproduce the timeout on a laptop, see why the replacement worker checks for a receipt and watch the original worker's late reply get rejected.

[Run the example](https://github.com/alaryum/quad-queue#try-the-failure-case) · [Read the queue](https://github.com/alaryum/quad-queue/blob/main/quad_queue/queue.py) · [Concurrency and recovery tests](https://github.com/alaryum/quad-queue/blob/main/tests/test_queue.py)

## [Multi-Head MLP-Mixer](https://github.com/alaryum/Multi-Head-MLP-Mixer) · WIAS Berlin

At WIAS I built a PyTorch model that learns a solution in seven stages. A checkpoint could load successfully and still change the prediction. Seven scale factors were missing from the saved state. The fix is one line, and the regression test checks the whole prediction after reload.

[See the change](https://github.com/alaryum/Multi-Head-MLP-Mixer/commit/081d8bff32254b9cec74cb1315eeb4347b9dd125) · [Reproduce the issue](https://github.com/alaryum/Multi-Head-MLP-Mixer/blob/main/check_reload.py) · [Regression tests](https://github.com/alaryum/Multi-Head-MLP-Mixer/blob/main/tests/test_checkpoint.py)

## [Earthquake Diffusion Model](https://github.com/alaryum/Earthquake-Diffusion-Model) · Kandilli Observatory

I built a model that generates seismic signals from event details such as depth and magnitude. We used the synthetic signals to expand the training set by 70%. The public example runs on generated inputs so the observatory's recordings stay private.

[Signal processing code](https://github.com/alaryum/Earthquake-Diffusion-Model/blob/main/conditioning.py) · [Tests for data alignment](https://github.com/alaryum/Earthquake-Diffusion-Model/blob/main/tests/test_conditioning.py)

---

[Optimizer experiments](https://github.com/alaryum/Natural-Gradient-Descent-for-PINN-training) · [Steam ratings](https://github.com/alaryum/Game-Ratings-Prediction) · [LinkedIn](https://www.linkedin.com/in/alaryum/)
