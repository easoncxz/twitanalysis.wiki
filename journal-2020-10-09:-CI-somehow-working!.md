# CI updates

Some green builds:

![image](https://user-images.githubusercontent.com/1837369/95462154-a1aab200-09d3-11eb-91ca-61e74e1951da.png)

They actually work. See this publish build that tries to upload a binary tarball into a Github "Release":

![image](https://user-images.githubusercontent.com/1837369/95462218-b8e99f80-09d3-11eb-8930-4224e1b3c236.png)

The Release actually does contain a file:

![image](https://user-images.githubusercontent.com/1837369/95462345-e20a3000-09d3-11eb-8e1e-c056607a9963.png)

# Connect frontend-backend

After getting rid of my playground stuff, here's the real app:

Login screen (static):

![image](https://user-images.githubusercontent.com/1837369/95462447-02d28580-09d4-11eb-8529-297dcaa5e050.png)

Link points to a dynamic endpoint on the backend, which redirects to Twitter's OAuth authorisation page:

![image](https://user-images.githubusercontent.com/1837369/95462507-14b42880-09d4-11eb-8b18-73b4a63b7736.png)

After being redirected back to another one of our dynamic endpoints, we redirect to a static page that holds the React app: (this page now has a secure cookie too)

![image](https://user-images.githubusercontent.com/1837369/95462520-18e04600-09d4-11eb-94f8-8501d5cc0811.png)
