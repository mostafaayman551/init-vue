<script setup>
import AvatarDropDown from "./AvatarDropDown.vue";
import LangSwitcher from "./LangSwitcher.vue";
import SearchInput from "./SearchInput.vue";
</script>
<template>
  <div
    class="flex justify-between items-center fixed top-0 bg-white start-0 w-full h-15 z-40 p-4 border-b border-[#e5e5e5]"
  >
    <div class="flex items-center gap-4">
      <SidebarTrigger class="md:hidden" />
      <img
        src="/kandil-logo.png"
        class="h-[44px] w-[100px] object-cover"
        alt="Company logo"
      />
    </div>
    <div class="flex items-center gap-4">
      <SearchInput />
      <div class="flex items-center gap-2">
        <AvatarDropDown />
        <LangSwitcher />
      </div>
    </div>
  </div>
</template>

<style scoped></style>
