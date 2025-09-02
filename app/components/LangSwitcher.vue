<script setup lang="ts">
import { Globe } from 'lucide-vue-next'
import {
  DropdownMenu,
  DropdownMenuTrigger,
  DropdownMenuContent,
  DropdownMenuItem,
} from '@/components/ui/dropdown-menu'
import { Button } from '@/components/ui/button'

const languages = [
  { code: 'en', label: 'English', flag: '🇬🇧' },
  { code: 'ar', label: 'العربية', flag: '🇸🇦' },
]
</script>

<template>
  <DropdownMenu>
    <DropdownMenuTrigger as-child>
      <Button
        variant="ghost"
        class="!ring-0 focus:!ring-0 focus:!ring-offset-0"
        size="icon"
        aria-label="Language Switcher"
      >
        <Globe class="h-7 w-7 cursor-pointer text-foreground" />
      </Button>
    </DropdownMenuTrigger>

    <DropdownMenuContent align="end">
      <DropdownMenuItem
        v-for="language in languages"
        :key="language.code"
        class="flex items-center gap-2 cursor-pointer"
      >
        <span class="text-lg">{{ language.flag }}</span>
        {{ language.label }}
      </DropdownMenuItem>
    </DropdownMenuContent>
  </DropdownMenu>
</template>
