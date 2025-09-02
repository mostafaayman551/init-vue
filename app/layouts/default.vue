<script setup lang="ts">
import AppSidebar from '~/components/AppSidebar.vue';
import Navbar from '~/components/Navbar.vue';
import { SidebarProvider } from '~/components/ui/sidebar';

</script>

<template>
  <SidebarProvider>
    <Navbar/>
    <AppSidebar />
    <main class="mt-15 p-2">
      <slot />
    </main>
  </SidebarProvider>
</template>