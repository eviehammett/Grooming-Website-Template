<template>
  <footer class="footer bg-dark text-light py-4 mt-auto">
    <div class="container">
      <div class="row align-items-center">
        <!-- Left side: Brand -->
        <div class="col-md-6 text-center text-md-start mb-3 mb-md-0">
          <h5 class="fw-bold mb-1">Pet Grooming</h5>
          <small>Professional care for your dogs & cats</small>
        </div>

        <!-- Right side: Social links -->
        <div class="col-md-6 text-center text-md-end">
          <a href="#" class="text-light me-3 fs-5"><i class="bi bi-facebook"></i></a>
          <a href="#" class="text-light me-3 fs-5"><i class="bi bi-instagram"></i></a>
          <a href="mailto:info@example.com" class="text-light fs-5"><i class="bi bi-envelope"></i></a>
        </div>
      </div>

      <hr class="border-secondary my-3" />

      <!-- Bottom row -->
      <div class="row">
        <div class="col text-center small">
          © {{ new Date().getFullYear() }} Pet Grooming. All rights reserved.
        </div>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  font-size: 0.9rem;
}
.bi {
  color: #ffffff;
  transition: color 0.2s;
}
.bi:hover {
  color: #8f8f8f;
  transition: color 0.2s;
}
</style>
