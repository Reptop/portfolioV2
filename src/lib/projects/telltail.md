---
title: "Telltail"
summary: "A website that allows users to submit a picture of their cat or dog and get a guess of the pet's breed. It uses two machine learning models, one for dogs and one for cats."
platform: "Desktop / Mobile"
source: "https://github.com/HackerManOSU/TellTail"
stack: "Vite, React, PyTorch, Python, Onnx, FastAPI"
date: "2025-04-12"
status: "Finished in 2025"
cover: "/projects/telltail.webp"
gallery: ["/projects/telltail2.webp", "/projects/telltail3.webp"]
---

### The problem
Animal shelters often have to guess the breed of the animals they take in, or pay a vet to find out. Our team wanted to make that as easy as uploading a photo.

### What I built
I trained the cat model and connected the first version of the frontend to the backend, so the site could show a breed for an uploaded photo. A teammate trained the dog model.

- **Cat model:** 67 breeds and coat types, 80% accuracy
- **Dog model:** 120 breeds, 91% accuracy

Both models were trained in PyTorch, then converted to ONNX so they can run right in the browser.

### The hard part
Getting the cat model to be accurate took a few tries. I swapped in a newer model, EfficientNetV2, but went back to the previous one because it was better at picking out features.

What worked was **fusing two models into one** and training on distorted versions of the photos, so the model learned to handle messier pictures. Training was also slow, even with a good GPU, so every mistake meant a long wait to try again.

### What I learned
Image augmentation is a must if you want a model to hold up on real photos. I also learned that a good model isn't just about the training data. How you treat the layers during training matters too.

I'm very happy with how this turned out, and I hope it can be a fun and useful tool for pet owners.
