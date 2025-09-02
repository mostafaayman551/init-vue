<script setup lang="ts">
import {
  Sidebar,
  SidebarContent,
  SidebarFooter,
  SidebarGroup,
  SidebarHeader,
} from "@/components/ui/sidebar";
import { House } from "lucide-vue-next";
const sidebarLinks = [
  {
    name: "Company Profile",
    link: "/company-profile",
  },
  {
    name: "Company Manuals",
    link: "/company-manuals",
  },
  {
    name: "Human Resources",
    link: "/human-resources",
  },
  {
    name: "Meeting Minutes",
    link: "/meeting-minutes",
  },
  {
    name: "Training Material",
    link: "/training-material-",
  },
  {
    name: "Consulting Projects",
    link: "/consulting-projects",
  },
  {
    name: "Process Parameters",
    link: "/process-parameters",
  },
  {
    name: "Photos Gallery",
    link: "/photos-gallery",
  },
  {
    name: "Suggestions",
    link: "/suggestions",
  },
  {
    name: "Useful Links",
    link: "/useful-links",
  },
  {
    name: "Network Administration",
    link: "/network-administration",
  },
  {
    name: "Events",
    link: "/events",
  },
  {
    name: "Application",
    link: "/application",
  },
];
</script>

<template>
  <Sidebar>
    <SidebarHeader class="mt-15" />
    <SidebarContent class="">
      <ul>
        <li>
          <NuxtLink to="/"></NuxtLink>
        </li>
      </ul>
    </SidebarContent>
    <SidebarFooter />
  </Sidebar>
</template>
